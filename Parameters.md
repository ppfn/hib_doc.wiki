The scattering calculation is controlled by GENERAL (system independent) and [SYSTEM](Basis-subroutines) parameters (those which are specific to a particular collision system).

More information on the collision systems which can be treated is given [here](Basis-subroutines).

The system independent parameters are:
- [ENERG](ENERG)
- [FSTFAC](FSTFAC)
- [INDOUT](https://www2.chem.umd.edu/groups/alexander/hibridon/hib43/indout.html)
- [IPRINT](https://www2.chem.umd.edu/groups/alexander/hibridon/hib43/iprint.html)
- [JOUT](https://www2.chem.umd.edu/groups/alexander/hibridon/hib43/jout.html)
- [JTOT1](https://www2.chem.umd.edu/groups/alexander/hibridon/hib43/jtot1.html) 
- [JTOT2](https://www2.chem.umd.edu/groups/alexander/hibridon/hib43/jtot1.html)
- [JTOTD](https://www2.chem.umd.edu/groups/alexander/hibridon/hib43/jtot1.html)
- [JLPAR](https://www2.chem.umd.edu/groups/alexander/hibridon/hib43/jlpar.html) 
- [LSCREEN](LSCREEN)
- [NERG](NERG)
- [NUMAX](NUMAX)
- [NUMIN](NUMIN) 
- [NUD](NUD)
- [RCUT](RCUT)
- [RENDAI](RENDAI)
- [RENDLD](RENDLD)
- [RINCR](RINCR) 
- [RSTART](RSTART)
- [SPAC](SPAC)
- [TOLAI](TOLAI)
- [XMU](XMU)



To change values of any parameters enter the command
PARAMETER1=VAL1,PARAMETER2=VAL2 etc.
Different parameters can be separated by commas or by semicolons
Note that values for the parameters [ENERG](https://www2.chem.umd.edu/groups/alexander/hibridon/hib43/energ.html), [INDOUT](https://www2.chem.umd.edu/groups/alexander/hibridon/hib43/indout.html), or [JOUT](https://www2.chem.umd.edu/groups/alexander/hibridon/hib43/jout.html) must be terminated by a backslash (\) if other PARAMETER=VAL strings follow, e.g.

ENERG=1000,2000\AIRYFL=T
The HibridonTM input parser is not case sensitive, so parameters can be entered in either upper or lower case. Parameters may be abbreviated, although you will be asked to re-enter the parameter if there is an ambiguity.
Go  for an example of how to enter and/or change parameters.

The [default](https://www2.chem.umd.edu/groups/alexander/hibridon/hib43/defaults.html) parameters are those for the collision of N2 with Ar, which is used a [test case](https://www2.chem.umd.edu/groups/alexander/hibridon/hib43/tests.html).