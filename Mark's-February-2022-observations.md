In https://github.com/turbomam/sample-annotator/tree/issue-47-poetry

https://github.com/turbomam/sample-annotator/commits/issue-47-poetry


- did some semi-manual reformatting, in the PyCharm default style
  - which style to follow? linting? how to automatically apply?
  - `black`? `autopep8`?
- not importing `pint`. can't remember why. too many similar sounding packages?
- commented out all of `utils/flatten.py`... lots of "problems" detected by PyCharm and I just wanted to forge ahead.
- not importing anything related to pipenv ecosystem
- actively working on `Makefile`
- added to `.gitignore` and removed redundant bits from previous version. checking in **selected** `.idea` content from PyCharm. based on
  - https://raw.githubusercontent.com/github/gitignore/main/Python.gitignore
  - https://github.com/github/gitignore/blob/main/Global/JetBrains.gitignore
- requiring python 3.9
- switched to poetry for dependency management, build, publish to PyPI etc.
  - requires installing poetry application
  - see `pyproject.toml`
  - run `poetry install` after cloning repo
  - moved legacy stuff into `pre-poetry`
  - haven't reinstated all command line scripts yet
- are we ready to publish to PyPI? what metadata to use?
- which testing framework? how to invoke?
  - `pytest`
  - `unittest`
- need to work on failing GH actions
- difference between `tests` and `examples`
  - where do inputs and outputs go
- new `logs` directory
- what documentation framework? I haven't touched any of this:
  - `config/`...
  - `docs`
  - `sphinx`
- documentation needs to be updated in general, esp. for poetry 
  - `ABOUT.md`
  - `CONTRIBUTING.md`
  - `README.md`
- logging best practices?


---

I have started a new `sample_annotator/clients/biosample_sqlite_client.py` and had trouble running it from a poetry script wrapper `sqlite_client_cli`

> ImportError: cannot import name 'Message' from 'sample_annotator.sample_annotator'
> (/Users/MAM/Documents/gitrepos/turbomam/sample-annotator/sample_annotator/sample_annotator.py)

Although I didn't have any trouble running it directly `python sample_annotator/clients/biosample_sqlite_client.py --help`

So I commented out the `Message` import from `.sample_annotator` in `sample_annotator/__init__.py`

My use case is documenting the values that appear in https://turbomam.github.io/mixs-source/rel_to_oxygen_enum/

---

need to add the following `setup.cfg` entry points back as `[tool.poetry.scripts]` in `pyproject.toml`

    sample-util = sample_annotator.sample_utils.main
    goldapi = sample_annotator.clients.gold_api

also check `setup.cfg` metadata against `pyproject.toml`




