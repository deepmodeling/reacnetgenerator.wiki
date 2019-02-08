# Python API

```python
from reacnetgenerator import ReacNetGenerator

rng = ReacNetGenerator(inputfiletype='lammpsbondfile',
                       inputfilename='bonds.reaxc',
                       atomname=['C', 'H', 'O'],
                       )
rng.runanddraw()
```