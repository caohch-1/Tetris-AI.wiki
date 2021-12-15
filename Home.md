Problem:

```ERROR: The system was unable to find the specified registry key or value.
Traceback (most recent call last):
  File "c:/Users/BAUM-PC/Desktop/Yeni klasör/pyswipl_drugstore-master/main.py", line 3, in <module>
    from pyswip import Prolog
  File "c:\Users\BAUM-PC\Desktop\Yeni klasör\pyswipl_drugstore-master\pyswip\__init__.py", line 29, in <module>
    from pyswip.prolog import Prolog
  File "c:\Users\BAUM-PC\Desktop\Yeni klasör\pyswipl_drugstore-master\pyswip\prolog.py", line 28, in <module>
    from pyswip.core import *
  File "c:\Users\BAUM-PC\Desktop\Yeni klasör\pyswipl_drugstore-master\pyswip\core.py", line 568, in <module>
    (_path, SWI_HOME_DIR) = _findSwipl()
  File "c:\Users\BAUM-PC\Desktop\Yeni klasör\pyswipl_drugstore-master\pyswip\core.py", line 411, in _findSwipl
    (path, swiHome) = _findSwiplWin()
  File "c:\Users\BAUM-PC\Desktop\Yeni klasör\pyswipl_drugstore-master\pyswip\core.py", line 208, in _findSwiplWin
    match = pattern.match(ret[-1])
IndexError: list index out of range
```

Solution:
[solution](https://stackoverflow.com/questions/59386690/indexerror-list-index-out-of-range-for-pyswip-library)
1. Make sure that your python and Prolog have the same version(32-bit or 64-bit)
2. To download the Prolog, go to this site:[SWI-Prolog-64bit ](https://www.swi-prolog.org/download/stable/bin/swipl-8.4.1-1.x64.exe.envelope)
3. Go to `anaconda\Lib\site-packages\pyswip\core.py` at line 180
4. Change `paths = [os.path.join(programFiles, r'pl\bin', dllName)` to `paths = [os.path.join(programFiles, r'swipl\bin', dllName)`
