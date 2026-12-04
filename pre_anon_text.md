 This gap leads us to ask what the advantages and
disadvantages of each library are, how their performa
nce differs in real applications, how their designs c
an be improved, and ultimately which library is best
suited for which usage. To answer this, we investigat
e three established coupling libraries that represent
 distinct approaches to the coupling problem, namely
the \ac{AIx} \cite{orland2025ciao}, SmartSim \cite{pa
rtee2022smartsim}, and the \ac{PhyDLL} \cite{Serhani2
024_phydll}. We compare their designs, evaluate their
 performance in three real-world coupled use cases, a
nd use the identified limitations to implement one op
timization in each of them. As developers of \ac{AIx}
, we ensure a fair comparison by integrating all libr
aries through a common interface, preserving the orig
inal coupling workflows, and tuning each library to i
ts best natively available configuration, as reasonab
ly achievable by engineers without modifying the libr
ary. We thus give, to our knowledge, the first compre
hensive evaluation of CFD-ML coupling libraries over
multiple use cases.

 The first use case is a coupling of a cla
ssical Transformer model with the MPI-based multi-phy
sics solver m-AIA \cite{Lintermann2020_zfs_maia}. Whi
le m-AIA supports a wide range of simulation applicat
ions, here it is used to investigate the energy savin
g potential of \ac{ADR} on airfoils. Spanwise traveli
ng surface waves manipulate the near-wall turbulent b
oundary layer, which has been shown to result in drag
 reductions of up to 31\% and energy savings of up to
 10\%. The high cost of this original investigation b
y \citet{albersDragReductionEnergy2020} has led \cite
t{sarmaPredictionTurbulentBoundary2024_mpdi} to intro
duce a specialized Transformer model which replaces m
ultiple time steps of the simulation loop to reach th
e steady state in fewer costly solver steps. The mode
l features 177 million parameters and is the most com
pute intensive in this evaluation. The practical coup
ling was then developed and evaluated in our previous
 work \cite{hilgersEvaluatingComputationalPerformance
2025}, on which we base our evaluation setup. To focu
s our resources on the coupling and not the simulatio
n or ML aspects, we adjust the coupling frequency and
 use the representative M grid with approximately 12
million cells to predict. Due to the size of the mode
l, the ML step of this case is dominated by the forwa
rd pass, while the transferred data volume is compara
tively small.

The first use case is a coupling of a cla
ssical Transformer model with the MPI-based multi-phy
sics solver m-AIA \cite{Lintermann2020_zfs_maia}. Whi
le m-AIA supports a wide range of simulation applicat
ions, here it is used to investigate the energy savin
g potential of \ac{ADR} on airfoils. Spanwise traveli
ng surface waves manipulate the near-wall turbulent b
oundary layer, which has been shown to result in drag
 reductions of up to 31\% and energy savings of up to
 10\%. The high cost of this original investigation b
y \citet{albersDragReductionEnergy2020} has led \cite
t{sarmaPredictionTurbulentBoundary2024_mpdi} to intro
duce a specialized Transformer model which replaces m
ultiple time steps of the simulation loop to reach th
e steady state in fewer costly solver steps. The mode
l features 177 million parameters and is the most com
pute intensive in this evaluation. The practical coup
ling was then developed and evaluated by \citet{hilge
rsEvaluatingComputationalPerformance2025}, on which w
e base our evaluation setup. To focus our resources o
n the coupling and not the simulation or ML aspects,
we adjust the coupling frequency and use the represen
tative M grid with approximately 12 million cells to
predict. Due to the size of the model, the ML step of
 this case is dominated by the forward pass, while th
e transferred data volume is comparatively small.

 We perform all experiments on the CLAIX-2023
cluster at RWTH Aachen University, which consists of
two distinct compute node types. The first type are t
raditional CPU-only nodes, equipped with Intel Xeon 8
468 Sapphire Rapids CPUs and up to 1024 GB of main me
mory. The second type features an identical CPU but i
s additionally equipped with four Nvidia H100 GPUs an
d always have 512 GB of main memory. Nodes are interc
onnected via an InfiniBand network that provides up t
o 25 GB/s of unidirectional communication bandwidth b
etween nodes. A fat-tree network structure ensures hi
gh bandwidth between all nodes. Due to the high utili
zation of the cluster at the time of writing, some co
nfigurations could not yet be measured, namely \ac{Ph
yDLL} with 96+96c4g and all libraries with 384+384c16
g in the CIAO use case, as well as the optimized Smar
tSim and \ac{PhyDLL} with 384+384c16g. We intend to c
omplete these measurements once the resources become
available.

The original published use cases usually coup
le using one specific library, and extending them to
include all three would naively require significant i
mplementation changes. To simplify and streamline the
 evaluation process, we extend the abstraction layer
between solvers and coupling libraries from our previ
ous work \cite{orland2025ciao,hilgersEvaluatingComput
ationalPerformance2025}. This \ac{CMI} is modular, ex
tensible, and reusable across different coupling case
s. It separates the responsibilities of the libraries
 and application logic and allows for run-time select
ion of the specific library and model. In this way, w
e reduce our implementation burden and ensure a consi
stent workflow across libraries. It is available on G
itHub\footnote{https://github.com/chrisb09/CPP-ML-Int
erface}. Our tests show that this additional abstract
ion layer adds only negligible overheads of up to 3.5
\% with CPU inference and 2.1\% with GPU inference. S
ince \ac{PhyDLL} leaves the ML side to the user, the
\ac{CMI} additionally provides the ML-side program, w
hich loads the model and performs the inference on th
e received data, including all data conversions and h
ost-device transfers. For each use case, the coupling
 workflow of the libraries that were not used in the
original work is kept identical to the original one.
Each library is used in the best configuration we det
ermined in preliminary tests, such as the number of d
atabase instances and threading settings for SmartSim
. In all use cases, SmartSim uses one database instan
ce per GPU node, configured with 96 threads per queue
.

 The original published use cases usually coup
le using one specific library, and extending them to
include all three would naively require significant i
mplementation changes. To simplify and streamline the
 evaluation process, we extend the abstraction layer
between solvers and coupling libraries introduced in
\cite{orland2025ciao,hilgersEvaluatingComputationalPe
rformance2025}. This \ac{CMI} is modular, extensible,
 and reusable across different coupling cases. It sep
arates the responsibilities of the libraries and appl
ication logic and allows for run-time selection of th
e specific library and model. In this way, we reduce
our implementation burden and ensure a consistent wor
kflow across libraries. It is available on GitHub\foo
tnote{https://github.com/chrisb09/CPP-ML-Interface}.
Our tests show that this additional abstraction layer
 adds only negligible overheads of up to 3.5\% with C
PU inference and 2.1\% with GPU inference. Since \ac{
PhyDLL} leaves the ML side to the user, the \ac{CMI}
additionally provides the ML-side program, which load
s the model and performs the inference on the receive
d data, including all data conversions and host-devic
e transfers. For each use case, the coupling workflow
 of the libraries that were not used in the original
work is kept identical to the original one. Each libr
ary is used in the best configuration we determined i
n preliminary tests, such as the number of database i
nstances and threading settings for SmartSim. In all
use cases, SmartSim uses one database instance per GP
U node, configured with 96 threads per queue.

Though the \ac{ML} coupling libraries above have
been applied to a number of cases, there does not yet
 exist a comprehensive investigation of their advanta
ges and disadvantages over multiple cases. Usually, u
sers implement their coupling in one of these and are
 not concerned with a detailed performance comparison
, relying on the library developers for optimization.
 The developers, in turn, have mostly investigated th
e scalability of their own library in the use cases c
losest to their work, such as \citet{balin2023situ} f
or SmartSim. Apart from our own limited comparison be
tween \ac{PhyDLL} and the then newly developed \ac{AI
x} in one use case \cite{orland2025ciao}, we are not
aware of any work comparing coupling libraries in a b
roader setting.

 The first use case is a coupling of a cla
ssical Transformer model with the MPI-based multi-phy
sics solver m-AIA \cite{Lintermann2020_zfs_maia}. Whi
le m-AIA supports a wide range of simulation applicat
ions, here it is used to investigate the energy savin
g potential of \ac{ADR} on airfoils. Spanwise traveli
ng surface waves manipulate the near-wall turbulent b
oundary layer, which has been shown to result in drag
 reductions of up to 31\% and energy savings of up to
 10\%. The high cost of this original investigation b
y \citet{albersDragReductionEnergy2020} has led \cite
t{sarmaPredictionTurbulentBoundary2024_mpdi} to intro
duce a specialized Transformer model which replaces m
ultiple time steps of the simulation loop to reach th
e steady state in fewer costly solver steps. The mode
l features 177 million parameters and is the most com
pute intensive in this evaluation. The practical coup
ling was then developed and evaluated by \citet{hilge
rsEvaluatingComputationalPerformance2025}, on which w
e base our evaluation setup. To focus our resources o
n the coupling and not the simulation or ML aspects,
we adjust the coupling frequency and use the represen
tative M grid with approximately 12 million cells to
predict. Due to the size of the model, the ML step of
 this case is dominated by the forward pass, while th
e transferred data volume is comparatively small.