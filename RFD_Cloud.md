# Activity - Cloud Version (Tamarind Bio API)

## Setup

**API Key**: Your instructor will provide an API key via Slack.

**Requirements**:
```bash
pip install requests
```

**Important Notes**:
- The Tamarind Bio API uses `rfdiffusion-all-atom` as the job type
- PDB files are specified by filename (string) in the `pdbFile` parameter
- You may need to upload PDB files to Tamarind separately, or they may need to be available in their system
- Consult with your instructor about:
  - How to upload custom PDB files
  - Which PDB files are already available in the system
  - The exact parameter names for advanced features (hotspots, potentials, noise scales, etc.)
- The example API call from Tamarind's documentation includes a `ligandCode` parameter for ligand binding - this is optional and not needed for basic binder design

## In-Class Activity

### Helper Script

Create a file called `rfd_api.py` to help with API requests:

```python
import requests
import time
import os

API_KEY = ""  # Set your API key here (from instructor via Slack)
BASE_URL = "https://app.tamarind.bio/api/"
HEADERS = {'x-api-key': API_KEY}

def submit_job(job_name, pdb_file, contigs, num_designs=5, **kwargs):
    """Submit a design job to Tamarind RFdiffusion API"""

    params = {
        "jobName": job_name,
        "type": "rfdiffusion-all-atom",
        "settings": {
            "pdbFile": pdb_file,
            "contigs": contigs,
            "numDesigns": num_designs,
            **kwargs
        }
    }

    response = requests.post(BASE_URL + "submit-job", headers=HEADERS, json=params)
    response.raise_for_status()
    result = response.json()
    print(f"Job submitted: {result}")
    return result

def check_job_status(job_id):
    """Check the status of a submitted job"""
    response = requests.get(BASE_URL + f"job-status/{job_id}", headers=HEADERS)
    response.raise_for_status()
    return response.json()

def download_results(job_id, output_dir="."):
    """Download results when job is complete"""
    response = requests.get(BASE_URL + f"job-results/{job_id}", headers=HEADERS)
    response.raise_for_status()

    results = response.json()
    os.makedirs(output_dir, exist_ok=True)

    # Save PDB files
    if "outputs" in results:
        for i, output in enumerate(results["outputs"]):
            pdb_path = f"{output_dir}/design_{i}.pdb"
            # Download the PDB file from the URL or save the content
            if isinstance(output, str) and output.startswith("http"):
                pdb_response = requests.get(output)
                with open(pdb_path, "w") as f:
                    f.write(pdb_response.text)
            else:
                with open(pdb_path, "w") as f:
                    f.write(output)

        print(f"Downloaded {len(results['outputs'])} designs to {output_dir}/")

    return results

def run_and_wait(job_name, pdb_file, contigs, num_designs=5, output_dir=".", check_interval=30, **kwargs):
    """Submit job and wait for completion"""

    result = submit_job(job_name, pdb_file, contigs, num_designs, **kwargs)
    job_id = result.get("jobId") or result.get("job_id")

    if not job_id:
        raise Exception(f"No job ID returned: {result}")

    print(f"Waiting for job {job_id} to complete...")

    while True:
        status = check_job_status(job_id)
        current_status = status.get("status", "unknown")
        print(f"Status: {current_status}")

        if current_status in ["completed", "success", "finished"]:
            return download_results(job_id, output_dir)
        elif current_status in ["failed", "error"]:
            raise Exception(f"Job failed: {status.get('error', 'Unknown error')}")

        time.sleep(check_interval)
```

---

1. **Setup for the activity.**
    1. Create a directory for the activity: `mkdir activity && cd activity`
    2. Create the `rfd_api.py` helper script in this directory (copy the code from above)
    3. **Important**: Edit `rfd_api.py` and add your API key on line 23: `API_KEY = "your-key-from-slack"`

2. **Generate unconditional monomers.**
    1. Make new folder for this example: `mkdir 1_uncond && cd 1_uncond`
    2. For unconditional generation, you don't need an input PDB. Create a Python script called `design_unconditional.py`:
    ```python
    import sys
    sys.path.append('..')
    from rfd_api import run_and_wait

    # For unconditional monomers, use empty string or null for pdbFile
    run_and_wait(
        job_name="unconditional_monomer",
        pdb_file="",  # No input PDB for unconditional
        contigs="75-150",  # Generate 75-150 residues
        num_designs=5,
        output_dir="outputs"
    )
    ```
    3. Run the script: `python design_unconditional.py`
        - What did the script create?
        - Look at the structures. What are kinds of topologies did you get?

3. **Generate monomers that scaffold a motif.**
    1. Make new folder for this example: `cd ../.. && mkdir 2_motifs && cd 2_motifs`
    2. Download the RSV-F protein structure:
    ```bash
    wget https://files.rcsb.org/download/5TPN.pdb
    ```
    3. Create a Python script called `design_motifscaffolding.py`:
    ```python
    import sys
    sys.path.append('..')
    from rfd_api import run_and_wait

    # Tamarind API expects just the filename (the PDB should be uploaded or available)
    run_and_wait(
        job_name="motif_scaffolding_RSV",
        pdb_file="5TPN.pdb",
        contigs="10-40,A163-181,10-40",  # Comma-separated format
        num_designs=5,
        output_dir="outputs"
    )
    ```
        - The backbone we're generating will have 10-40 residues (randomly sampled), then the motif residues 163-181 (inclusive) on chain A of the input, then 10-40 residues (randomly sampled).
        - **Note**: You may need to upload 5TPN.pdb to Tamarind first, or reference it if it's already in their system. Check with your instructor.
    4. Run the script: `python design_motifscaffolding.py`
        - Look at the structures. How well is the motif scaffolded?

4. **Generate partially diffused structures.**
    1. Make new folder for this example: `cd ../.. && mkdir 3_partial && cd 3_partial`
    2. Download the 2KL8 structure:
    ```bash
    wget https://files.rcsb.org/download/2KL8.pdb
    ```
    3. Create a Python script called `design_partialdiffusion.py`:
    ```python
    import sys
    sys.path.append('..')
    from rfd_api import run_and_wait

    run_and_wait(
        job_name="partial_diffusion_2KL8",
        pdb_file="2KL8.pdb",
        contigs="79-79",  # Keep same length
        num_designs=5,
        output_dir="outputs",
        partialT=10  # 10 steps = 20% of trajectory (check API docs for correct param name)
    )
    ```
        - Here we're generating diversity around a particular fold by noising and denoising 10 steps (20% of the full trajectory). We're adding noise to the entire structure (all 79 residues), but part of the structure can also be held fixed.
        - **Note**: The parameter name for partial diffusion may vary - check Tamarind API documentation or ask your instructor.
    4. Run the script: `python design_partialdiffusion.py`
        - Look at the structures. How similar are the outputs to the original structure?

5. **Generate binders with hotspots.**
    1. Make new folder for this example: `cd ../.. && mkdir 4_hotspot && cd 4_hotspot`
    2. For this example, we'll use the insulin receptor. You may need to get the PDB from your instructor or the RFdiffusion examples directory.
    3. Create a Python script called `design_ppi.py`:
    ```python
    import sys
    sys.path.append('..')
    from rfd_api import run_and_wait

    run_and_wait(
        job_name="insulin_binder_hotspot",
        pdb_file="insulin_target.pdb",
        contigs="A1-150,0,70-100",  # Target residues, chainbreak (0), binder length
        num_designs=5,
        output_dir="outputs",
        hotspotRes=["A59", "A83", "A91"],  # Hotspot residues (check API param name)
        noiseScaleCa=0,  # Reduce noise for better quality (check API param name)
        noiseScaleFrame=0
    )
    ```
        - Here, we're designing binders to insulin receptor. The contig describes the protein we want: residues 1-150 of the A chain of the receptor, a chainbreak (we don't want to fuse the binder and target!), a 70-100 residue binder to be diffused. We also tell diffusion to target three specific residues, specifically residues 59, 83 and 91 of chain A. Finally, we reduce the noise added during inference to 0 to improve the quality of the designs.
        - **Note**: Hotspot and noise parameter names may vary in the Tamarind API - check documentation or ask your instructor for the correct parameter names.
    4. Run the script: `python design_ppi.py`
        - Look at the structures. What are the topologies of your binders?

6. **Generate fold-conditioned structures.**
    1. Make new folder for this example: `cd ../.. && mkdir 5_fold_cond && cd 5_fold_cond`
    2. **Note**: Fold-conditioned design with custom scaffolds may not be fully supported via the Tamarind API or may require a different approach. Consult with your instructor for:
        - Whether this feature is available via the API
        - How to upload scaffold directories if supported
        - Alternative approaches for specifying fold topology
    3. If supported, the approach would be similar to:
    ```python
    import sys
    sys.path.append('..')
    from rfd_api import run_and_wait

    # Scaffold-guided design (verify API support first)
    run_and_wait(
        job_name="timbarrel_fold_conditioned",
        pdb_file="",  # No input PDB for monomer
        contigs="",  # May be specified differently for fold-conditioned
        num_designs=5,
        output_dir="outputs",
        scaffoldGuided=True,  # Check API parameter names
        scaffoldDir="tim_barrel_scaffold/"  # May require file upload
    )
    ```
        - What do the files in the scaffold folder represent?
        - Here, we're making a TIM barrel by providing course-grained specification of the fold.
    4. **Skip this section if not supported via API** - you'll use the local RFdiffusion installation for fold-conditioned design instead.

7. **Generate oligomers of various symmetries.**
    1. Make new folder for this example: `cd ../.. && mkdir 6_symmetry && cd 6_symmetry`

    2. **Generate cyclic oligomers:**
        1. Create `design_cyclic_oligos.py`:
        ```python
        import sys
        sys.path.append('..')
        from rfd_api import run_and_wait

        run_and_wait(
            job_name="cyclic_C4_oligomer",
            pdb_file="",  # No input PDB
            contigs="200-200",  # Total 200 residues = 50 per chain for C4
            num_designs=5,
            output_dir="outputs_C4",
            symmetry="C4",  # Check API parameter name
            guidingPotentials=["monomer_ROG:1.0", "interface_contacts:0.1"],  # Check format
            guideScale=2.0,
            guideDecay="quadratic"
        )
        ```
            - In this example, we generate 5 designs of C4 symmetric oligomers. We apply an external potential to promote contacts both within (with a relative weight of 1) and between chains (relative weight 0.1). We specify that we want to apply these potentials to all chains, with a guide scale of 2.0 (a sensible starting point). We decay this potential with quadratic form, so that it is applied more strongly initially. We specify a total length of 200 aa, so each chain is 50 residues long.
            - **Note**: Symmetry and potential parameter names/formats may vary - check API documentation.
        2. Run the script: `python design_cyclic_oligos.py`
            - Do the structures have the desired symmetry?
            - What topologies are found in the individual subunits?

    3. **Generate dihedral oligomers:**
        1. Create `design_dihedral_oligos.py`:
        ```python
        import sys
        sys.path.append('..')
        from rfd_api import run_and_wait

        run_and_wait(
            job_name="dihedral_D2_oligomer",
            pdb_file="",
            contigs="320-320",  # Total 320 residues = 80 per chain for D2
            num_designs=2,
            output_dir="outputs_D2",
            symmetry="D2",
            guidingPotentials=["monomer_ROG:1.0", "interface_contacts:0.1"],
            guideScale=2.0,
            guideDecay="quadratic"
        )
        ```
            - In this example, we generate 2 D2 symmetric oligomers. We also apply an external potential to promote contacts both within (with a relative weight of 1) and between chains (relative weight 0.1). We specify that we want to apply these potentials to all chains, with a guide scale of 2.0. We decay this potential with quadratic form. We specify a total length of 320 aa, so each chain is 80 residues long.
        2. Run the script: `python design_dihedral_oligos.py`
            - Do the structures have the desired symmetry?
            - What topologies are found in the individual subunits?

    4. **Generate tetrahedral oligomers:**
        1. Create `design_tetrahedral_oligos.py`:
        ```python
        import sys
        sys.path.append('..')
        from rfd_api import run_and_wait

        run_and_wait(
            job_name="tetrahedral_T_oligomer",
            pdb_file="",
            contigs="720-720",  # Total 720 residues = 60 per chain for T symmetry
            num_designs=2,
            output_dir="outputs_T",
            symmetry="T",
            guidingPotentials=["monomer_ROG:1.0", "interface_contacts:0.1"],
            guideScale=2.0,
            guideDecay="quadratic"
        )
        ```
            - In this example, we generate tetrahedral symmetric oligomers. This external potential promotes contacts both within (with a relative weight of 1) and between chains (relative weight 0.1). We specify that we want to apply these potentials to all chains, with a guide scale of 2.0. We decay this potential with quadratic form. We specify a total length of 720 aa, so each chain is 60 residues long.
        2. Run the script: `python design_tetrahedral_oligos.py`
            - Do the structures have the desired symmetry?
            - What topologies are found in the individual subunits?

---

## Project Time

**(Use your target protein)**

### Milestone 1: Target Preparation & Initial Exploration
- Set up your project directory structure
- Download your assigned target PDB from RCSB
- Identify the binding surface and hotspot residues from the table below
- Run 2-3 test API requests to verify your setup is working correctly

### Milestone 2: Unconditional Binder Generation
- Generate at least 10 unconditional binders of length 70-100 towards your target protein.
    - Is there a particular epitope on the target that RFdiffusion prefers?
    - Is there a particular binder topology that RFdiffusion prefers?

**Example script** (`project_unconditional.py`):
```python
import sys
sys.path.append('..')
from rfd_api import run_and_wait

# Replace with your target PDB filename and residue range
# Example: For PD-L1 (5O45), use "A1-238" or the appropriate chain/residues
run_and_wait(
    job_name="unconditional_binders_TARGETNAME",
    pdb_file="YOUR_TARGET.pdb",  # e.g., "5O45.pdb"
    contigs="CHAIN##-##,0,70-100",  # e.g., "A1-238,0,70-100"
    num_designs=10,
    output_dir="unconditional_binders"
)
```

### Milestone 3: Hotspot-Guided Binder Design
- Each of the targets that were assigned were previously used in binder design experiments ([1](https://www.nature.com/articles/s41586-023-06415-8), [2](https://www.biorxiv.org/content/10.1101/2024.09.30.615802)). These experiments made use of hotspots located on the target proteins. Generate at least 10 binders towards your target protein using the hotspots below.
    - Is there a particular binder topology that RFdiffusion prefers to generate?

    | Target | UniProt ID | PDB ID | Hotspot Residues (chain and residue index from PDB) |
    | --- | --- | --- | --- |
    | PD-L1 | [Q9NZQ7](https://www.uniprot.org/uniprotkb/Q9NZQ7/entry) | [5O45](https://www.rcsb.org/structure/5O45) | A56, A115, A123 |
    | IL-7Rɑ | [P16871](https://www.uniprot.org/uniprotkb/P16871/entry) | [3DI3](https://www.rcsb.org/structure/3DI3) | B58, B80, B139 |
    | TrkA receptor  | [P04629](https://www.uniprot.org/uniprotkb/P04629/entry) | [1WWW](https://www.rcsb.org/structure/1WWW) | X294, X296, X333 |
    | IFNAR2 | [P48551](https://www.uniprot.org/uniprotkb/P48551/entry) | [2LAG](https://www.rcsb.org/structure/2LAG) | B52, B82, B98 |
    | Bet v 1-A | [P15494](https://www.uniprot.org/uniprotkb/P15494/entry) | [1BV1](https://www.rcsb.org/structure/1bv1) | A24, A28, A43 |

**Example script** (`project_hotspot.py`):
```python
import sys
sys.path.append('..')
from rfd_api import run_and_wait

# Example for PD-L1 with hotspots A56, A115, A123
run_and_wait(
    job_name="hotspot_binders_TARGETNAME",
    pdb_file="YOUR_TARGET.pdb",  # e.g., "5O45.pdb"
    contigs="CHAIN##-##,0,70-100",  # e.g., "A1-238,0,70-100"
    num_designs=10,
    output_dir="hotspot_binders",
    hotspotRes=["CHAIN##", "CHAIN##", "CHAIN##"],  # e.g., ["A56", "A115", "A123"]
    noiseScaleCa=0,  # Check API parameter names
    noiseScaleFrame=0
)
```

**Note**: Verify the correct parameter names for hotspots and noise scales with the Tamarind API documentation or your instructor.

### Milestone 4: Potential Optimization
- Potentials can be powerful ways to bias the generation process. Try at least 3 different combinations of potentials, generating 5 backbones with each. Be sure to use hotspots for these generations too!
    - How did the potentials change your outputs?
    - Did you find a particularly useful configuration of potentials?

**Example potential configurations to try** (`project_potentials.py`):
```python
import sys
sys.path.append('..')
from rfd_api import run_and_wait

# Configuration 1: Strong interface contacts
run_and_wait(
    job_name="potentials_config1",
    pdb_file="YOUR_TARGET.pdb",
    contigs="CHAIN##-##,0,70-100",
    num_designs=5,
    output_dir="potentials_config1",
    hotspotRes=["CHAIN##", "CHAIN##", "CHAIN##"],
    guidingPotentials=["interface_contacts:0.5"],  # Check API format
    guideScale=3.0
)

# Configuration 2: Balanced ROG and contacts
run_and_wait(
    job_name="potentials_config2",
    pdb_file="YOUR_TARGET.pdb",
    contigs="CHAIN##-##,0,70-100",
    num_designs=5,
    output_dir="potentials_config2",
    hotspotRes=["CHAIN##", "CHAIN##", "CHAIN##"],
    guidingPotentials=["monomer_ROG:1.0", "interface_contacts:0.2"],
    guideScale=2.0
)

# Configuration 3: Shape complementarity focus
run_and_wait(
    job_name="potentials_config3",
    pdb_file="YOUR_TARGET.pdb",
    contigs="CHAIN##-##,0,70-100",
    num_designs=5,
    output_dir="potentials_config3",
    hotspotRes=["CHAIN##", "CHAIN##", "CHAIN##"],
    guidingPotentials=["binder_ROG:0.5", "interface_contacts:0.3"],
    guideScale=2.5
)
```

**Note**: Verify the correct parameter names and format for potentials with the Tamarind API documentation or your instructor.

### Milestone 5: Analysis & Selection
- Compare your unconditional vs. hotspot-guided vs. potential-optimized designs
- Identify your top 3-5 most promising binder designs
- Document what makes these designs stand out (binding pose, topology, contact with hotspots, etc.)

---

## Troubleshooting Guide

### Common Issues & Solutions

| Problem | Likely Cause | Solution |
|---------|-------------|----------|
| **"401 Unauthorized"** | Invalid or missing API key | Check that `API_KEY` is set in `rfd_api.py` (line 23) with your key from Slack |
| **"Connection refused" or timeout** | API endpoint down or network issue | Check your internet connection, verify API base URL in `rfd_api.py` |
| **Job status stays "pending" forever** | Server overload or queue backup | Wait longer (check every 30-60 seconds), contact instructor if >30 min |
| **Job fails with "invalid parameters"** | Incorrect parameter format or values | Check parameter names match Tamarind API docs, verify contig format is comma-separated |
| **"FileNotFoundError" for input PDB** | PDB file doesn't exist or wrong path | Use `ls *.pdb` to verify file exists, PDB files may need to be uploaded to Tamarind first |
| **API returns empty designs list** | Job failed but error not reported | Check job status response for error messages, try job with `num_designs=1` to test |
| **Binders don't contact target** | Incorrect contig specification | Verify `,0,` chainbreak syntax (not `/0`), check target residue range in PDB |
| **Binders don't contact hotspots** | Hotspot residues incorrect or wrong param name | Verify chain IDs/residue numbers (use PyMOL), check `hotspotRes` parameter name with instructor |
| **Rate limit errors** | Too many requests in short time | Add delays between submissions, increase `check_interval` in `run_and_wait()` |
| **Very slow job completion** | Normal for complex designs or server queue | Tetrahedral oligomers can take 30+ min. Job ID persists so you can check later |
| **Downloaded PDBs look corrupted** | API response parsing error | Check that `rfd_api.py` correctly handles the response format, ask instructor for API response structure |
| **Python import errors** | Missing requests library or wrong directory | Run `pip install requests`, verify `sys.path.append('..')` points to directory with `rfd_api.py` |

### Tips for Success
- **Check your PDB file first**: Use PyMOL or ChimeraX to verify chain IDs and residue numbering before submitting
- **Start small**: Test with `num_designs=1` first to verify your setup works
- **Save your job IDs**: Keep a log of job IDs and parameters in case you need to retrieve results later
- **Use descriptive output directories**: Include key parameters in directory names (e.g., `hotspot_A59_A83_A91/`)
- **Monitor API usage**: Be mindful of API rate limits and costs (if applicable)
- **Test API connection first**: Submit a simple unconditional monomer job to verify your API key and connection work
- **Keep your API key secure**: Don't commit it to GitHub or share it publicly

### API-Specific Notes
- The API endpoint and parameter format shown here are **examples** - verify the actual API specification with your instructor
- Some advanced features (like fold-conditioned design with custom scaffolds) may require different API endpoints or file upload methods
- Check the API documentation for rate limits, maximum job sizes, and timeout policies
