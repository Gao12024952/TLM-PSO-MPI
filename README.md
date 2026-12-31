# Two-Layer Co-Evolutionary Multi-Population PSO for Multiple Path Coverage in MPI Program Mutation Testing

This repository provides the implementation and replication materials for the paper **“Two-Layer Co-Evolutionary Multi-Population PSO for Multiple Path Coverage in MPI Program Mutation Testing.”**

The project implements a mutation test data generation method for multiple mutation-based path coverage in MPI programs. It combines inner-level cooperative optimization among particle swarms associated with different process subpaths with outer-level cooperative evolution among particle swarms associated with different target paths. The proposed **Two-Layer Co-Evolutionary Multi-Population Particle Swarm Optimization algorithm (TLM_PSO)** reduces redundant searches in the multi-process input space and reuses useful search information among aggregated and divergent path pairs to improve test data generation efficiency.
## 1. Environment

### 1.1 Hardware

The experiments reported in the paper were conducted using the following hardware environment:

- **Operating system:** Windows 10, 64-bit
- **CPU:** Intel Core i7 processor
- **Memory:** 16 GB RAM

### 1.2 Software

- **Python:** 3.12.4 or later
- **Python environment:** Anaconda base environment
- **mpi4py:** 4.0.3 or later
- **openpyxl:** 3.1.2 or later

Install the required Python packages using:

```bash
pip install -r requirements.txt
```

## 2. Core Experimental Settings

The following settings are used in the implemented experiments.

### 2.1 Input Space and Process Decomposition

Each candidate test input is represented as a five-dimensional vector:

`X = (x, y, z, w, m)`

For Program P1, the input ranges are:

- **x:** `[10, 100]`
- **y:** `[40, 100]`
- **z:** `[30, 300]`
- **w:** `[20, 100]`
- **m:** `[1, 10]`

The process-relevant variable subsets are:

- **Main process:** `(x, y, z, w, m)`
- **Subprocess 1:** `(x, y, z)`
- **Subprocess 2:** `(y, z, w)`
- **Subprocess 3:** `(z, w, m)`

### 2.2 Subprocess Swarm Parameters

- **Number of subprocess swarms:** 3
- **Particle dimension:** 3
- **Swarm size:** 5
- **Inertia weight:** `w = 0.729`
- **Acceleration coefficients:** `c1 = 2.0`, `c2 = 2.0`
- **Velocity range:** `[-100, 100]`
- **Local evolution interval:** `GENL = 3`
- **Information-exchange frequency:** every 3 updates
- **Particle-migration ratio:** 30%

### 2.3 Cooperative Swarm Parameters

- **Particle dimension:** 5
- **Swarm size:** 26
- **Inertia weight:** `w = 0.729`
- **Acceleration coefficients:** `c1 = 2.0`, `c2 = 2.0`
- **Velocity range:** `[-100, 100]`
- **Global evolution interval:** `GENO = 5`
- **Information-exchange frequency:** every 5 updates
- **Particle-migration ratio:** 30%
- **Number of feedback particles:** `H = 2`

### 2.4 Outer-Level Information Exchange

- **Aggregated path pairs:** exchange high-fitness particles.
- **Divergent path pairs:** migrate low-fitness particles.
- **Received particles:** re-evaluated using the receiving target path.

## 3. Framework Overview

The following figures illustrate the construction of the program under test, the overall workflow of the proposed method, and the two-layer co-evolutionary mechanism.

### 3.1 Construction of the Program Under Test

<p align="center">
  <img src="Picture/figure1.jpg" width="95%">
</p>

<p align="center">
  <em>Figure 1. Original MPI program and the corresponding program under test after inserting mutant branches.</em>
</p>

### 3.2 Overall Framework of TLM_PSO

<p align="center">
  <img src="Picture/figure2.jpg" width="95%">
</p>

<p align="center">
  <em>Figure 2. Overall framework of the proposed Two-Layer Co-Evolutionary Multi-Population Particle Swarm Optimization algorithm (TLM_PSO).</em>
</p>

### 3.3 Two-Layer Co-Evolutionary Mechanism

<p align="center">
  <img src="Picture/figure3.jpg" width="95%">
</p>

<p align="center">
  <em>Figure 3. Two-Level Multi-Population PSO (TLM-PSO) for Co-Evolution.</em>
</p>

## 4. Core Modules


- **Path-pair determination:** Target paths are paired according to path similarity, forming aggregated path pairs with high similarity and divergent path pairs with low similarity.

- **Process-relevant variable decomposition:** The complete input vector is decomposed into variable subsets according to the variables affecting each process subpath.

- **Inner-level cooperative optimization:** Subprocess swarms search the process-relevant variable subsets, while the cooperative swarm combines and evaluates the partial solutions in the complete input space.

- **Outer-level co-evolution:**
  - **Aggregated path pairs:** High-fitness particles are exchanged to reuse useful search information and accelerate convergence.
  - **Divergent path pairs:** Low-fitness particles are migrated to introduce heterogeneous information and improve population diversity.

- **Multi-path test data generation:** The inner- and outer-level strategies are coordinated to generate test data covering multiple target mutation-based paths.
  
## 5. Algorithms

### Algorithm 1: Two-Level Co-Evolutionary Multi-Population PSO for Test Data Generation

```text
Input:
    Full paths set P = {p_1, p_2, ..., p_n} for a parallel
    program P; Parameters

Output:
    Test data set for each full path p_k, covering all its
    subpaths p_k^0 to p_k^(m-1)

1:  Initialize particle swarms O_k and O_k^i ∈ O_k with
    the input variables of process G^i
2:  while the termination condition for test data generation
    is not met do
3:      for iter = 1 to maximum iterations do
4:          for each particle x_(k,j)^i in O_k^i do
5:              Evaluate the fitness of x_(k,j)^i on
                subpath p_k^i
6:              PSO performs evolutionary operations
7:          end for
8:          for each full-path task T_k do
9:              if the inner-level evolution condition is met then
10:                 Call Algorithm 2 to exchange information
                    among the inner-level swarms O_k^0 to
                    O_k^(m-1)
11:             end if
12:             Evaluate the fitness of the full path for T_k
13:             Update gbest_k if the current global fitness
                is better
14:         end for
15:         if the outer-level evolution condition is met then
16:             Call Algorithm 3 to perform information transfer
                between aggregated/divergent path pairs and
                update the elite sets
17:         end if
18:     end for
19: end while
20: return the test data set for all full paths
```

### Algorithm 2: Inner-Level Cooperative PSO for a Single Multi-Process Path

```text
Input:
    A full path
    p_k = p_k^0 || p_k^1 || ... || p_k^(m-1);
    Parameters

Output:
    Test data covering p_k

1:  Evolve each O_k^i in parallel within its respective process
2:  Pause evolution if a message-passing statement waits for
    information from other processes
3:  while the termination condition is not met do
4:      for each sub-swarm O_k^i
        (i = 1, 2, ..., m - 1) do
5:          if evolution reaches λ generations then
6:              Select α high-fitness particles
                x_(k,h)^i, h = 1, 2, ..., α
7:              Transmit these particles to the cooperative
                swarm O_k^0
8:              Pause the evolution of O_k^i and wait for
                messages from O_k^0
9:          end if
10:     end for
11:     Evolve O_k^0 with the combined particles
12:     if the test data cover p_k or the maximum number of
        iterations is reached then
13:         Terminate all swarms
            O_k^0, O_k^1, ..., O_k^(m-1)
14:         Go to Line 27
15:     end if
16:     if the evolution of O_k^0 reaches φ iterations then
17:         Select β high-fitness particles
            x_(k,h)^0, h = 1, 2, ..., β
18:         Transmit these particles to the respective
            sub-swarms O_k^i according to their variable
            requirements
19:         Pause the evolution of O_k^0 and wait for messages
            from the sub-swarms
20:     end if
21:     for each sub-swarm O_k^i
        (i = 1, 2, ..., m - 1) do
22:         Receive new particles from O_k^0
23:         Randomly replace particles in swarm O_k^i with
            the received particles
24:         Resume the evolution of O_k^i
25:     end for
26: end while
27: return the test data covering the full path p_k
```

### Algorithm 3: Outer-Level Co-Evolutionary PSO Strategy for Aggregated and Divergent Path Pairs

```text
Input:
    Set of full paths p = {p_1, p_2, ..., p_L},
    where p_k = p_k^0 || p_k^1 || ... || p_k^(m-1);
    Parameters

Output:
    Test data set covering all full paths

1:  For each aggregated pair <p_a, p_b> or divergent pair
    <p_a, p_c>, establish cooperative relationships
2:  Initialize the elite particle sets H_a^i = ∅ for all O_a^i
3:  while the termination condition is not met do
4:      for each aggregated path pair do
5:          for each path p_b in the aggregated pair
            <p_a, p_b> and each sub-swarm O_b^i do
6:              if evolution reaches λ iterations then
7:                  Select τ high-fitness particles from O_b^i
                    and transmit them to the corresponding O_a^i
8:                  Update H_a^i with the received particles,
                    retaining the top τ fitness values
9:              end if
10:         end for
11:         for each particle in O_a^i at generation g do
12:             Current position: X^i(g);
                velocity: V^i(g)
13:             Personal best: Pb_a(g);
                global best: Gb_a(g)
14:         end for
15:         Obtain the decision parameter k_tp using Eq. (12)
16:         Generate a random value rand ∈ [0, 1]
17:         if rand > k_tp then
18:             Update velocity using traditional PSO according
                to Eq. (6)
19:         else
20:             Select a cooperative particle C_b^b(g*) from H_a^i
21:             Update velocity with cooperative information
                according to Eq. (13)
22:         end if
23:         Update the particle position according to Eq. (7)
24:     end for
25:     for each divergent path pair do
26:         for the cooperative swarm O_a^0 of path p_a in the
            divergent pair <p_a, p_c> do
27:             if evolution reaches φ generations then
28:                 Sort all particles in O_a^0 in ascending order
                    according to their fitness values
29:                 Select θ% × Size^i particles with low
                    fitness values
30:                 Transmit these low-fitness particles
                    Low_(a,j)^0 to the cooperative swarm O_c^0
                    of path p_c
31:             end if
32:             Calculate the new fitness values of particles
                Low_(a,j)^0
                (j = 1, 2, ..., θ% × Size^i)
                using the objective function of p_c
33:             if the new fitness of Low_(a,j)^0 is better than
                that of some particle x_(c,j)^0 in O_c^0 then
34:                 Replace the original particle x_(c,j)^0
                    with Low_(a,j)^0
35:             end if
36:         end for
37:     end for
38:     Check the termination condition:
        all paths are covered or the maximum number of
        iterations is reached
39: end while
40: return the test data set for all target paths
```
## 6. Framework Implementation

### 6.1 Implementation Overview

The proposed TLM_PSO framework is implemented in Python using `mpi4py` for inter-process communication. The framework implementation is integrated into the corresponding `TLM_PSO.py` scripts under the `experiments/` directory.

For example, the complete experimental implementation for Program P1 can be accessed through the following link:

- [TLM_PSO.py — Implementation for Program P1](experiments/P1_tests/test_unit_1/RQ1/TLM_PSO.py)

The implementation consists of three main components: the overall TLM_PSO framework, inner-level cooperative optimization, and outer-level co-evolution.

Section 5 presents the algorithmic descriptions of the proposed method. This section provides implementation-oriented pseudocode that illustrates the organization of the Python functions, particle swarm operations, and MPI communication mechanisms.

The correspondence between the proposed algorithms and their principal implementation components is summarized below.

| Algorithm | Functionality | Corresponding Python Functions and Classes |
|---|---|---|
| Algorithm 1 | Overall framework and experimental execution | `main()`, `run_single_experiment()` |
| Algorithm 1 | Path similarity calculation and path pairing | `calculate_similarity()`, `precompute_pairing_relationships()` |
| Algorithm 2 | Subprocess swarm optimization | `PSO`, `PSO.updateParticles()` |
| Algorithm 2 | Cooperative swarm optimization | `PSO5D`, `PSO5D.updateParticles()` |
| Algorithm 2 | Local particle selection | `PSO.getTopParticles()` |
| Algorithm 2 | Particle combination and swarm initialization | `PSO5D.initializeSwarmFromLocalPSO()` |
| Algorithm 2 | MPI path execution and fitness evaluation | `PSO5D.generateMPIPaths()`, `PSO5D.calculateFitnessBasedOnPaths()` |
| Algorithm 2 | Particle feedback and replacement | `PSO5D.getTopParticlesForFeedback()`, `PSO.incorporateFeedbackParticles()` |
| Algorithm 3 | Information exchange between aggregated path pairs | `PSO.updateParticles()`, `PSO5D.updateParticles()` |
| Algorithm 3 | Particle migration between divergent path pairs | `PSO.updateParticles()`, `PSO5D.updateParticles()` |
| Algorithm 3 | Termination notification | `notifyPartnerOfGlobalTermination()` |

The following descriptions use Program P1 as an example to illustrate the implementation of the proposed framework.

### 6.2 Implementation of the Overall TLM_PSO Framework

The overall framework is primarily implemented in `main()` and `run_single_experiment()`.

The `main()` function initializes the MPI environment, determines path-pair relationships, manages experimental repetitions, and collects experimental results. The `run_single_experiment()` function coordinates the optimization of multiple target paths through MPI process groups.

Each target path is assigned an MPI process group consisting of one cooperative process and three subprocesses.

| Group Rank | Swarm | Input Variables | Python Class |
|---|---|---|---|
| 0 | Cooperative swarm | `(x, y, z, w, m)` | `PSO5D` |
| 1 | Subprocess swarm 1 | `(x, y, z)` | `PSO` |
| 2 | Subprocess swarm 2 | `(y, z, w)` | `PSO` |
| 3 | Subprocess swarm 3 | `(z, w, m)` | `PSO` |

**Implementation-oriented pseudocode of Algorithm 1**

```text
Algorithm 1: Overall Implementation of TLM_PSO

Input:
    targetPathsSets       Set of target mutation-based paths
    MAX_ITERATIONS        Maximum number of iterations
    procs_per_group       Number of processes per group
    PSO parameters

Output:
    Generated test data and experimental results

01: Initialize the MPI environment
02: comm ← MPI.COMM_WORLD
03: rank ← comm.Get_rank()
04: size ← comm.Get_size()
05: procs_per_group ← 4

06: if rank = 0 then
07:     Calculate path and subpath similarities
08:     pairing_info ← precompute_pairing_relationships(...)
09:     Determine aggregated and divergent path pairs
10: end if

11: Broadcast pairing_info using comm.bcast()

12: for each experimental execution do
13:     Call run_single_experiment(...)
14:     Initialize experimental and communication states

15:     path_set_index ← rank // procs_per_group
16:     group_rank ← rank mod procs_per_group
17:     Create the corresponding MPI communicator group_comm

18:     Retrieve the target path and partner information

19:     if group_rank = 0 then
20:         Initialize the cooperative swarm using PSO5D
21:     else
22:         Initialize the subprocess swarm using PSO
23:         Assign the corresponding target subpath
24:     end if

25:     Initialize iteration and solution_found

26:     while the termination condition is not satisfied do
27:         if the inner-level cooperation condition is met then
28:             Perform the cooperative phase in Algorithm 2
29:         else
30:             Each subprocess swarm executes
                PSO.updateParticles()
31:         end if

32:         Perform outer-level information transfer within
            the particle update operations according to
            Algorithm 3 when applicable

33:         Check the full-path coverage condition
34:         Synchronize the processes using group_comm.Barrier()
35:         Update the iteration counter
36:     end while

37:     Notify the corresponding partner processes
38:     Collect the best position and fitness value
39:     Record execution time, iterations, and evaluations
40:     Return the experimental results
41: end for

42: Collect the results from all participating process groups
43: Export the results using save_all_results_to_excel(...)
44: return the generated test data and experimental results
```

The aggregated and divergent path-pair relationships are determined before the optimization process. The resulting partner information is distributed to the corresponding MPI processes and subsequently used during outer-level co-evolution.

### 6.3 Implementation of Inner-Level Cooperative PSO

The inner-level cooperative optimization is implemented through the interaction between the `PSO` and `PSO5D` classes.

The subprocess swarms independently optimize their process-relevant input variables. After a specified number of local evolution iterations, high-fitness particles are transmitted to the cooperative swarm through MPI communication.

The cooperative swarm combines the received partial solutions into complete candidate test inputs and performs optimization in the complete input space. High-fitness particles are subsequently projected onto the corresponding subprocess input spaces and transmitted back to the subprocess swarms.

**Implementation-oriented pseudocode of Algorithm 2**

```text
Algorithm 2: Inner-Level Cooperative PSO Implementation

Input:
    global_target_paths    Target path of the process group
    pso_local              Subprocess swarm
    pso_global             Cooperative swarm
    group_comm             Intra-group MPI communicator
    λ                      Local evolution interval
    φ                      Cooperative evolution interval
    α                      Number of selected local particles
    β                      Number of feedback particles

Output:
    Updated particle swarms and candidate test data

01: After λ local evolution iterations:

02: if group_rank ∈ {1, 2, 3} then
03:     top_particles ← pso_local.getTopParticles(top_n=α)
04:     Extract particle positions and fitness values
05:     group_comm.send(top_particles,
                        dest=0, tag=100+group_rank)
06:     Suspend local evolution and wait for cooperation
07: end if

08: if group_rank = 0 then
09:     P1 ← group_comm.recv(source=1, tag=101)
10:     P2 ← group_comm.recv(source=2, tag=102)
11:     P3 ← group_comm.recv(source=3, tag=103)

12:     Call pso_global.initializeSwarmFromLocalPSO(
            P1, P2, P3)

13:     Combine the received local particle positions
        into complete candidate input vectors

14:     Construct the cooperative swarm using the
        combined candidates and retained particles
15: end if

16: for global_step = 1 to φ do
17:     if group_rank = 0 then
18:         Call pso_global.updateParticles(
                global_target_paths)

19:         During the particle update:
20:             Update particle velocities and positions
21:             Execute generateMPIPaths(position)
22:             Obtain the execution paths of all processes
23:             Evaluate calculateFitnessBasedOnPaths(...)
24:             Update personal and global best positions

25:         if gBestFitness = OPTIMAL_FITNESS then
26:             solution_found ← True
27:         end if

28:         Send solution_found to all subprocesses
            using MPI tag 999

29:     else
30:         for each cooperative particle do
31:             Receive the process-relevant input variables
                using MPI tags 1, 2, and 3

32:             if group_rank = 1 then
33:                 path ← mutation_process1(x, y, z)
34:                 group_comm.send(path, dest=0, tag=11)

35:             else if group_rank = 2 then
36:                 path ← mutation_process2(y, z, w)
37:                 group_comm.send(path, dest=0, tag=21)

38:             else if group_rank = 3 then
39:                 path ← mutation_process3(z, w, m)
40:                 group_comm.send(path, dest=0, tag=31)
41:             end if
42:         end for

43:         solution_found ← group_comm.recv(
                source=0, tag=999)
44:     end if

45:     if solution_found or the iteration limit is reached then
46:         Terminate the cooperative evolution
47:         break
48:     end if

49:     Synchronize the participating processes
50: end for

51: if the termination condition is not satisfied then
52:     if group_rank = 0 then
53:         feedback ← pso_global.getTopParticlesForFeedback(
                top_n=β)

54:         Project the selected particles onto the
            corresponding subprocess input spaces

55:         group_comm.send(feedback[0], dest=1, tag=201)
56:         group_comm.send(feedback[1], dest=2, tag=202)
57:         group_comm.send(feedback[2], dest=3, tag=203)

58:     else
59:         feedback_particles ← group_comm.recv(
                source=0, tag=200+group_rank)

60:         Call pso_local.incorporateFeedbackParticles(
                feedback_particles)

61:         Randomly replace selected local particles
62:         Re-evaluate the updated particles
63:         Resume local evolution
64:     end if
65: end if

66: return the updated swarms and candidate test data
```

The main MPI message tags used for inner-level cooperation are summarized below.

| MPI Tag | Communication Direction | Description |
|---|---|---|
| `101`, `102`, `103` | Subprocesses → Cooperative process | Transmission of high-fitness local particles |
| `1`, `2`, `3` | Cooperative process → Subprocesses | Transmission of candidate input variables |
| `11`, `21`, `31` | Subprocesses → Cooperative process | Transmission of executed subpaths |
| `201`, `202`, `203` | Cooperative process → Subprocesses | Transmission of feedback particles |
| `999` | Cooperative process → Subprocesses | Notification of the target-path coverage status |

### 6.4 Implementation of Outer-Level Co-Evolutionary PSO

The outer-level co-evolutionary strategy is integrated into the `updateParticles()` methods of both the `PSO` and `PSO5D` classes.

The partner relationships are obtained from `precompute_pairing_relationships()`. Each participating swarm maintains the corresponding partner information and exchanges particles through the global MPI communicator.

Two information-transfer strategies are employed:

- **Aggregated path pairs:** High-fitness particles are exchanged to guide particle evolution and reuse useful search information.
- **Divergent path pairs:** Low-fitness particles are migrated and re-evaluated under the receiving swarm's objective function to improve population diversity.

The information-transfer decision parameter `k_tp` determines whether cooperative information is introduced into the particle velocity update.

**Implementation-oriented pseudocode of Algorithm 3**

```text
Algorithm 3: Outer-Level Co-Evolutionary PSO Implementation

Input:
    swarm                 Current particle swarm
    global_comm           Global MPI communicator
    high_partner_rank     Aggregated-path partner rank
    low_partner_rank      Divergent-path partner rank
    high_similarity       Similarity of aggregated paths
    COMM_FREQUENCY        Information-exchange frequency
    MIGRATION_FREQUENCY   Particle-migration frequency
    θ                     Particle-migration ratio
    μ                     Information-transfer parameter

Output:
    Updated particle swarm and best solution

01: During each call to updateParticles():

02: Update the swarm evolution counter
03: Initialize the current-generation best fitness

04: // Information reception for aggregated path pairs

05: if high_partner_rank is available then
06:     while global_comm.Iprobe(
            source=high_partner_rank, tag=high_tag) do

07:         partner_data ← global_comm.recv(
                source=high_partner_rank, tag=high_tag)

08:         if partner_data indicates termination then
09:             Mark the partner as finished
10:             Clear the corresponding cooperative information
11:         else
12:             Re-evaluate the received particle using
                the current target path or subpath

13:             Update the retained elite information
                according to the local fitness value
14:         end if
15:     end while
16: end if

17: // Information-transfer decision

18: k_tp ← high_similarity / μ
19: rand ← random value in [0, 1]

20: if cooperative information is available and rand ≤ k_tp then
21:     Select a cooperative particle C
22:     use_high_partner ← True
23: else
24:     use_high_partner ← False
25: end if

26: // Particle velocity and position updates

27: for each particle in swarm do
28:     for each dimension d do
29:         Generate random coefficients r1 and r2

30:         V[d] ← w × V[d]
                   + c1 × r1 × (pBest[d] - X[d])
                   + c2 × r2 × (gBest[d] - X[d])

31:         if use_high_partner then
32:             Generate a random coefficient r3
33:             V[d] ← V[d] + c3 × r3 × (C[d] - X[d])
34:         end if

35:         Apply velocity boundary constraints
36:         X[d] ← X[d] + V[d]
37:         Apply input-domain boundary constraints
38:     end for

39:     if the current swarm is a subprocess swarm then
40:         Evaluate calculateFitnessBasedOnPath(...)
41:     else
42:         Obtain execution paths using generateMPIPaths(...)
43:         Evaluate calculateFitnessBasedOnPaths(...)
44:     end if

45:     Update pBest and gBest
46:     Update the current-generation best particle
47: end for

48: // Information transmission for aggregated path pairs

49: if the aggregated partner is active and
        the information-exchange condition is met then

50:     Select high-fitness particle information
51:     request ← global_comm.isend(
            selected_data, dest=high_partner_rank, tag=high_tag)
52:     request.Wait()
53: end if

54: // Particle migration for divergent path pairs

55: if the divergent partner is active and
        the migration condition is met then

56:     Sort particles in ascending order of fitness
57:     num_migrate ← floor(SWARM_SIZE × θ)
58:     Select num_migrate low-fitness particles

59:     request ← global_comm.isend(
            migration_candidates,
            dest=low_partner_rank, tag=low_tag)
60:     request.Wait()
61: end if

62: if the divergent partner is active and
        global_comm.Iprobe(
            source=low_partner_rank, tag=low_tag) then

63:     incoming_candidates ← global_comm.recv(
            source=low_partner_rank, tag=low_tag)

64:     Identify low-fitness particles in the current swarm

65:     for each received candidate do
66:         Re-evaluate the candidate using the
            receiving swarm's objective function

67:         if the candidate has better fitness than
                the corresponding local particle then

68:             Replace the local particle
69:             Update its position and fitness
70:             Update pBest and gBest when applicable
71:         end if
72:     end for
73: end if

74: return the updated swarm and best solution
```

The MPI message tags used for outer-level particle exchange are summarized below.

| MPI Tag | Swarm Type | Description |
|---|---|---|
| `100` | Subprocess swarm | High-fitness particle exchange between aggregated subpaths |
| `300` | Cooperative swarm | High-fitness particle exchange between aggregated full paths |
| `400` | Subprocess swarm | Low-fitness particle migration between divergent subpaths |
| `600` | Cooperative swarm | Low-fitness particle migration between divergent full paths |

The outer-level information-transfer operations are performed within the particle update methods. The `Iprobe()` operation checks whether an incoming message is available, `recv()` receives the corresponding particle information, and `isend()` initiates message transmission.

Through these operations, the proposed framework coordinates inner-level optimization within each target path and outer-level co-evolution among different target paths.

## 7. Quick Start

The repository contains the TLM_PSO implementations for six MPI benchmark programs. Each experimental script performs 25 executions, including 5 warm-up executions and 20 formal independent runs, and automatically exports the statistical results.

### 7.1 Clone the Repository

```bash
git clone https://github.com/Gao12024952/TLM-PSO-MPI.git
cd TLM-PSO-MPI
```

### 7.2 Install Dependencies

Install the required Python packages using:

```bash
pip install -r requirements.txt
```

An MPI runtime must also be installed before executing the programs. The MPI environment can be checked using:

```bash
mpiexec --version
```

### 7.3 Run an Experiment

For example, run the RQ1 experiment for Program P1 using:

```bash
mpiexec -n 4 python "experiments/P1_tests/test_unit_1/RQ1/TLM_PSO.py"
```

The number of MPI processes is determined by:

Number of MPI processes = Number of target paths × 4

Each target path is assigned four MPI processes, including one main process and three subprocesses. Therefore, when one target path is executed, -n 4 should be used. When multiple target paths are executed concurrently, the value following -n should be adjusted according to the total number of target paths.

### 7.4 Experimental Results

The experimental results are automatically saved in the `experimental_results/` directory. The generated files include:

- `success.xlsx`: path-coverage success results
- `time.xlsx`: total execution time
- `iterations.xlsx`: number of iterations
- `evaluations.xlsx`: number of fitness evaluations

The first five executions are treated as warm-up runs and are excluded from the final statistical results.

## 8. Repository Structure

```text
TLM-PSO-MPI/
├── Picture/
│   ├── figure1.jpg
│   ├── figure2.jpg
│   └── figure3.jpg
│
├── experiments/
│   ├── P1_tests/
│   │   └── test_unit_1/
│   │       └── RQ1/
│   │           └── TLM_PSO.py
│   │           └── IC_PSO.py
│   │           └── PSO.py
│   │       └── RQ2/
│   │       └── RQ3/
│   │       └── unit.txt
│   ├── P2_tests/
│   ├── P3_tests/
│   ├── P4_tests/
│   ├── P5_tests/
│   └── P6_tests/
│
├── subjects/
│   ├── P1_Intelligent_Learning_Platform/
│           └── P1_Intelligent_Learning_Platform.py
│   ├── P2_Industrial_Production_Line_Analysis/
│   ├── P3_Business_Intelligence_Analysis/
│   ├── P4_Urban_Operations_Monitoring/
│   ├── P5_Scientific_and_Engineering_Computing/
│   └── P6_UAV_System_Monitoring/
│
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```
## 9. Comparative Experiments

The `experiments/` directory contains the scripts used for the baseline comparisons and ablation studies corresponding to RQ1–RQ3. The scripts are organized according to the benchmark program, test unit, and research question.

| Research Question | Script | Purpose |
|---|---|---|
| RQ1–RQ3 | `TLM_PSO.py` | Implements the complete TLM_PSO method, including the inner-level cooperative PSO, the outer-level co-evolutionary PSO, similarity-based path pairing, differentiated strategies for aggregated and divergent path pairs, and the information-transfer decision parameter `k_tp`. |
| RQ1 | `PSO.py` | Uses traditional PSO without inner-level or outer-level cooperative evolution and serves as the basic comparison method. |
| RQ1 | `IC_PSO.py` | Retains only the inner-level cooperative PSO for a single multi-process path and removes outer-level cooperation among different target paths. It is used to evaluate the independent contribution of IC_PSO. |
| RQ2 | `TLM_PSO-ra.py` | Randomly constructs path pairs and uniformly applies the aggregated-path-pair cooperative strategy to all path pairs. The `k_tp` parameter is removed, and information exchange is performed in every generation. |
| RQ2 | `TLM_PSO-rd.py` | Randomly constructs path pairs and uniformly applies the divergent-path-pair cooperative strategy to all path pairs. It evaluates the importance of similarity- and divergence-guided path pairing. |
| RQ3 | `TLM_PSO-sa.py` | Retains similarity-based path pairing and the aggregated-path-pair cooperative strategy, while removing the divergent-path-pair cooperative strategy. It evaluates the contribution of information sharing among similar paths to convergence acceleration. |
| RQ3 | `TLM_PSO-noKtp.py` | Removes the information-transfer decision parameter `k_tp` while retaining the other components of TLM_PSO. Cooperative information is therefore adopted without dynamic decision control, allowing the effect of `k_tp` on stability and convergence to be evaluated. |
| RQ3 | `TLM_PSO-sd.py` | Retains similarity-based path pairing and the divergent-path-pair cooperative strategy, while removing the aggregated-path-pair cooperative strategy. It evaluates the contribution of heterogeneous particle migration to population diversity and global search ability. |

## 10. License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## 11. Acknowledgments and Provenance of Experiment Subjects

The six experiment subjects (P1–P6) used in this replication package were independently developed for the experimental evaluation. Their application scenarios, representative variables, and system decomposition were inspired by related publications and open-source software frameworks. We express our sincere gratitude to the original authors and development teams for their contributions. The detailed provenance is as follows:

- **P1 :** Inspired by the Open University Learning Analytics Dataset (OULAD) proposed by Kuzilek et al. [35]. The learning-analytics scenario and representative indicators, including learning progress, knowledge mastery, study duration, and platform interaction, were used as references when constructing this MPI subject program.

- **P2 :** Inspired by the MPI program-under-test organization and mutation-based path-coverage scenario presented by Dang et al. [21]. The subject was independently developed to represent production-speed, quality, energy-consumption, personnel-efficiency, and equipment-condition analysis in an industrial production-line environment.

- **P3 :** Inspired by the business-intelligence framework described by Negash [36]. The subject integrates customer relationship management, financial-risk assessment, market-competitiveness analysis, supply-chain optimization, and human-resource management into a multi-process business-analysis scenario.

- **P4 :** Inspired by the CityPulse large-scale data analytics framework for smart cities proposed by Puiu et al. [37]. The subject combines traffic-flow monitoring, environmental-quality analysis, energy-consumption assessment, public-safety evaluation, logistics-distribution analysis, and population-mobility monitoring.

- **P5 :** Developed according to the mini-application concept described by Doerfler et al. [38]. The subject provides simplified MPI-based computational scenarios involving fluid dynamics, heat transfer, quantum mechanics, molecular dynamics, celestial mechanics, and material-stress analysis.

- **P6 :** Inspired by the modular PX4 robotics framework proposed by Meier et al. [39]. The subject integrates flight control, battery-energy management, navigation and positioning, visual acquisition, obstacle avoidance, communication transmission, mission-payload monitoring, and environmental adaptation.

The source code of P1–P6 was independently implemented for this replication package and was not directly copied from the cited publications or open-source projects. The references mainly provided inspiration for the application scenarios, system decomposition, and representative input variables.


