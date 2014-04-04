**BEFORE committing anything** please follow the steps below:

1. Do an update: **git pull (or) git fetch && git merge** <-- Ensure your changes are compatible with the latest code.
2. **Re-test** your changes: Run OWTF, make sure **basic functionality works** + what you changed is still working.
3. Make sure everything is working as expected: run all the tests before committing: cd tests; ./run_tests.py --all.
4. Make sure the your code is PEP-8 compliant by running (requires [flake8](https://pypi.python.org/pypi/flake8) module.) 
   
```
    FILES=$(git diff --cached --name-only --diff-filter=ACM | grep -e '\.py$')
 
    if [ -n "$FILES" ]; then
        flake8 -r $FILES
    fi
```

   This can also be used a pre-commit Git hook. For more information, refer to [Git hooks](http://git-scm.com/docs/githooks.html).
   
5. Once you are happy that your changes are working, please add the details to the [changelog](https://github.com/7a/owtf/blob/master/readme/CHANGELOG)
6. Please try to use commit messages of this form - 
**OWTF  _version_number_  _version_name_:  MESSAGE**
7. Commit to the trunk: **git push origin master**


If you haven't read [Contributor's README](https://github.com/7a/owtf/wiki/Contributor%27s-README), you are recommended to read it before contributing.

**NOTE: Due to the recent changes in the OWTF repo, all contributors are suggested to use a fresh clone of the repo**
