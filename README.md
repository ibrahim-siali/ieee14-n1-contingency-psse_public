# IEEE 14 Bus N-1 Contingency Study

Ibrahim Si Ali, August 2026.

Every branch and every machine is outaged individually and the power flow
re-solved, giving twenty five single element contingencies. Seventeen solve
within limits, five produce thermal overloads, one fails to converge, one
islands a bus and one is not a well posed contingency, so the network is not
N-1 secure. No contingency that solved placed a bus outside 0.90 to 1.10 pu,
and every violation is therefore thermal and arises from a branch outage.

| Path | Contents |
|---|---|
| `cases/` | files supplied to PSS/E: the solved base case, the same network as raw text, and the subsystem, monitored element and contingency definitions |
| `results/` | files PSS/E produced: the distribution factor file and the AC contingency results |

## Reproducing it

`cases/ieee14_base.sav` opens in any edition including the free Xplore tier,
since fourteen buses sit well inside its fifty bus cap. Solved with tap, area
interchange, phase shift and switched shunt adjustment disabled, it converges in
one iteration to 232.4 MW at the swing bus, 259.0 MW of load and 13.39 MW of
losses, which are the published figures; the off nominal tap ratios belong to
the published data and are held fixed, because allowing PSS/E to step them
yields a different network from the test system. Build Distribution Factor File
over the three `cases/` text files, followed by AC Contingency Solution,
regenerates the contents of `results/`.

## Results

| Outage | Worst loading | Binding branch |
|---|---|---|
| 2-3 | 240.9% of rate B | 3-4 |
| 5-6 | 139.4% | 9-10, and four further branches over limit |
| 1-5 | 108.3% | 2-5 |
| 4-7 | 104.1% | 4-9 |
| 7-9 | 101.0% | 4-9 |

Bus 3 carries 94.2 MW, the largest load in the system and over a third of the
259 MW total, and it reaches the network through two branches only, so the loss
of 2-3 forces the whole of that load through 3-4 at 101.2 MVA against a normal
24 MVA. Transformer 5-6 is one of three paths from 132 kV into the 33 kV network
and its loss overloads five branches simultaneously. No machine outage violates
a limit, although the reactive sources prove mutually dependent: losing the bus 3
condenser drives the bus 2 generator to its 50 Mvar ceiling, and losing that
generator drives the condenser to its 40 Mvar ceiling.

Three outages yield no numbers, and none of them is a defect in the case. Branch
1-2 does not converge, since bus 1 is the swing and reaches the network only
through 1-2 and 1-5. Transformer 7-8 islands bus 8, whose condenser is radially
fed, costing 17.6 Mvar of reactive support and no load at all. The machine at
bus 1 cannot be screened, because a type 3 bus supplies the system slack whether
or not a machine is in service on it, and the solver consequently returns a
converged case injecting some 232 MW from a bus carrying neither generator nor
load.

All twenty five outages were cross-checked against PSS/E's own ACCC. Twenty four
agree to within 0.00003 MVA on any branch flow and 0.000000 pu on any bus
voltage, and the twenty fifth is the swing machine outage, where both methods err
identically because they share a solver.

## Qualifications

The IEEE 14 bus data carries no branch ratings, so rate A was constructed as the
intact flow plus 40 per cent, rounded up to the next 5 MVA with a 20 MVA floor,
and rate B is 1.2 times rate A. Every percentage above is therefore measured
against an invented quantity: 3-4 carrying 101.2 MVA is a result about the
IEEE 14 bus system, whereas 240.9 per cent is not.

Nine buses exceed 1.05 pu with the network intact, because the published system
schedules the swing at 1.06 pu and the condensers at 1.07 and 1.09 pu, so the
intact case fails a textbook 0.95 to 1.05 pu screen before any outage is applied;
the limit was left unchanged rather than widened.

`results/ieee14.acc` records its source case as `C:\ieee14\ieee14_base.sav`,
which will not resolve on another machine, though the results read back
regardless and both generated files can be rebuilt in two dialogs.

## Licence

[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). The IEEE
14 bus test system is the 1962 AEP extract published in the IEEE Common Data
Format and is not claimed here. See `LICENSE`.
