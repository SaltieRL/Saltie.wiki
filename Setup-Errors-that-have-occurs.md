## Numpy not found:
### Error:
`E:\RLBOT\Saltie-master>runner.py`
`Traceback (most recent call last):`
  `File "E:\RLBOT\Saltie-master\runner.py", line 13, in <module>`
    `import bot_manager`
  `File "E:\RLBOT\Saltie-master\bot_manager.py", line 10, in <module>`
    `import numpy as np`
`ImportError: No module named numpy`

## Solution
May be running it through a different python instance:

`c:\Python36-32\python.exe E:\RLBOT\Saltie-master\runner.py`

Instead run it explicitly with the python instance that you installed tensorflow on