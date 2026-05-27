# Python

# `pyenv` - python and virtual environment management
 `pyenv` - For environment management a useful tool is `pyenv`, available [at its github.com/pyenv](https://github.com/pyenv/pyenv) repo. Useful for managing python environment, installations (i.e. which version you have available) and setting global or local default binaries. 
 
 Remember: 
- After installing, put the 
```bash
export PYENV_ROOT="$HOME/.pyenv"
[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init - bash)"
```

in your `.bashrc` (or whatever the equivalent for your shell) so its binaries are available. Also, install the \<insert your OS\> [Python build dependencies](https://github.com/pyenv/pyenv/wiki#suggested-build-environment).