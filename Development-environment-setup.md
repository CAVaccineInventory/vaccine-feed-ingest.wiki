`vaccine-feed-ingest`'s command line tooling is written in Python, but you can contribute [pipeline stages](https://github.com/CAVaccineInventory/vaccine-feed-ingest/wiki/Runner---Pipeline-Stages) in most scripting languages. Currently we run `bash` and `python`, but are open to more!

To get started helping out, you first need to set up the `vaccine-feed-ingest` cli. 

These instructions assume you have configured `git` on your machine, have [cloned this repo](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository), and are working from the root directory of the repo (`cd vaccine-feed-ingest` after cloning).

Once you have set up your development environment, see [running `vaccine-feed-ingest`](https://github.com/CAVaccineInventory/vaccine-feed-ingest/wiki/Run-%60vaccine-feed-ingest%60).

## Quick Setup on macOS

1.  Run the setup script:

    ```sh
    bash ./setup.sh
    ```

1. Test your installation!

    ```sh
    poetry run vaccine-feed-ingest --help
    ```

## Advanced / Manual setup

If you'd prefer to run commands by hand or are running Linux (or WSL), [check out the advanced setup instructions](https://github.com/CAVaccineInventory/vaccine-feed-ingest/wiki/Manual-Development-environment-setup)
