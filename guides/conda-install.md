# Installing Miniforge (Python)

- Miniforge is a lightweight Python distribution that includes the Conda package
  and environment manager and uses the `conda-forge` channel.
- If you already have Miniforge, Miniconda, or Anaconda installed, you can use
  your existing Conda installation to create the course environment.

## Installation

1. Download the installer for your operating system and processor from the
   [Miniforge website](https://conda-forge.org/download/).
    - For macOS, choose the installer for Apple Silicon or Intel, depending on
      your hardware. See [this guide](https://support.apple.com/guide/mac-help/get-system-information-about-your-mac-syspr35536/mac)
      to identify your processor.
2. Follow the installer instructions for your platform.
    - On Windows, select **Add Miniforge3 to my PATH environment variable**.
      This option is unchecked by default. Selecting it lets other programs
      find `conda` outside the Miniforge Prompt. After installation, open the
      Miniforge Prompt.
    - On macOS or Linux, open a new terminal after installation.
3. Run `conda --version` to confirm that Conda is available.

## Creating a Conda environment

-   Miniforge includes a default Conda environment called `base`.
-   Create the course-specific environment from the environment definition file
    [`environment.yml`](../environment.yml) so you use the same Python and package
    versions as the instructor.

To create the environment, you can use *one* of the following alternatives:

1. Creating the environment using the `environment.yml` file on your computer:
    
    -   Open the Miniforge Prompt (Windows) or the terminal (macOS, Linux)
        and change to the folder where you cloned the course repository 
        (the one that contains `environment.yml`):

        On Windows, use something like:
        ```cmd
        cd "c:\Users\username\path\to\FIE463-V27"
        ```

        On macOS or Linux, use something like:
        ```bash
        cd "/Users/username/path/to/FIE463-V27"
        ```

    -   Run the following command:
        ```bash
        conda env create -f environment.yml
        ```

2.  Creating the environment using the `environment.yml` file from GitHub directly 
    (if you are unsure where `environment.yml` is located on your system):
    
    -   Open the Miniforge Prompt (Windows) or the terminal (macOS, Linux) and run the following commands:
        ```bash
        curl -O https://raw.githubusercontent.com/richardfoltyn/FIE463-V27/main/environment.yml
        conda env create -f environment.yml
        ```

If everything worked out, you should see the following message at the end of the output:
```bash
# To activate this environment, use
#
#     $ conda activate FIE463
#
# To deactivate an active environment, use
#
#     $ conda deactivate

```
