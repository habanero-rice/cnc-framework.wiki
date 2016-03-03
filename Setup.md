# Installation and Setup

## Setup with OCR

The Habanero CnC framework is included in the X-Stack Traleika Glacier (TG)
project's apps repository as one of the "high-level languages" for OCR.
You should clone the entire repository, hosted on the X-Stack project website.
Enter the following commands to set up your X-Stack TG project root directory
and clone the latest version of X-Stack OCR and apps repositories:

    mkdir xstg
    cd xstg
    git clone --branch dev/master https://xstack.exascale-tech.com/git/public/ocr.git
    git clone --branch dev/master https://xstack.exascale-tech.com/git/public/apps.git

Note that we use the `dev/master` branch in the above commands in order to get the most current versions of the codebases (the `master` branches are updated much less frequently). The CnC-OCR root directory (which contains the README, LICENSE, etc) should be located at `xstg/apps/hll/cnc/`. The expected directory structure is as follows:

 * `xstg/` : the root xstack ("Traleika Glacier") project source directory (`XSTG_ROOT`)
 * `xstg/ocr/` : the source root for OCR
 * `xstg/apps/` : the source root for xstack apps, libraries, etc
 * `xstg/apps/hll/` : high-level-languages for OCR
 * `xstg/apps/hll/cnc/` : CnC root directory (`UCNC_ROOT`)

To set the needed environment variables, navigate to the CnC-OCR root directory and source `setup_env.sh`:

    source setup_env.sh

This script sets the `XSTG_ROOT` variable to point to the xstack project root, `UCNC_ROOT` to point to the CnC-OCR root, and updates the `PATH` to include the CnC-OCR bin directory (which contains the graph translator and other tools).

You can also clone the CnC Framework repository directly from GitHub,
and manually set the `XSTG_ROOT` environment variable before running the `setup_env.sh` script.

You can verify the installation by running the `$UCNC_ROOT/test/run_tests.sh` script.
The script builds, runs, and verifies the results of a few simple CnC-OCR test programs.
More interesting example applications can be found in the `$UCNC_ROOT/examples` directory.

## Setup with Intel CnC

See the instructions in [`README.md`](../blob/master/README.md) for more details about using the CnC Framework with Intel CnC (iCnC).