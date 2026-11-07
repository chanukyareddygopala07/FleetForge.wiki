<h1><span>FleetForge Wiki</span></h1><div><div><a href="https://images.openai.com/static-rsc-4/NtNC1iLvqS0MdeWts-puN1QIGl2DkT6U0thROTqJyt9yweTD_-PpokcOktBTx1ktT5QEHUKsjzk83VRZv2HXCOYf2XEhseLvrTTVen6nphA_2D0KX9PtBTlCQ7R5hRX948bvy7gbfjzuOPe04b86nE8oC4Yv0C8m7G6edsDfVgo?purpose=inline">Nuvo-10108GC Cuts Warehouse AMR Collision Rate 91% with GPU-Accelerated 3D Vision</a><div><div></div></div><div></div><div><div><div><div></div></div><span></span></div></div><div><a href="https://neteon.ai/blog/nuvo-10108gc-cuts-warehouse-amr-collision-rate-91-with-gpu-accelerated-3d-vision/?utm_source=chatgpt.com"><span>neteon.ai</span></a></div></div></div><p><span><span>FleetForge — Multi-Robot Fleet Coordination and Autonomous Warehouse Simulation</span></span></p><p><span>FleetForge is an engineering platform for multi-agent pathfinding, warehouse fleet coordination, task allocation, conflict resolution, deterministic simulation, benchmarking and robotics integration.</span></p><p><span>Its goal is to explore how multiple autonomous robots can navigate shared warehouse environments safely and efficiently while coordinating tasks and responding to dynamic events.</span></p><p><div>Core simulation implemented</div> <div>ROS 2 / Gazebo runtime validation pending</div></p><div></div><h1><span>1. Introduction</span></h1><h2><span>1.1 What is FleetForge?</span></h2><p><span>Modern warehouses increasingly depend on autonomous mobile robots (AMRs) to transport goods, move inventory and coordinate logistics operations.</span></p><p><span>When several robots operate in the same environment, individual pathfinding is not enough. The system must also handle:</span></p><ul><li><div><div><p><span>Multiple robots competing for shared paths.</span></p></div></div></li><li><div><div><p><span>Collision and edge-swap prevention.</span></p></div></div></li><li><div><div><p><span>Task assignment and prioritization.</span></p></div></div></li><li><div><div><p><span>Congestion and bottlenecks.</span></p></div></div></li><li><div><div><p><span>Deadlock detection and recovery.</span></p></div></div></li><li><div><div><p><span>Robot failures and dynamic obstacles.</span></p></div></div></li><li><div><div><p><span>Performance measurement and reproducible experiments.</span></p></div></div></li></ul><p><span>FleetForge addresses these engineering challenges through a modular fleet coordination architecture.</span></p><h2><span>1.2 Core objectives</span></h2><ol><li><div><div><p><span>Develop reliable multi-agent pathfinding algorithms.</span></p></div></div></li><li><div><div><p><span>Coordinate multiple robots in shared warehouse environments.</span></p></div></div></li><li><div><div><p><span>Prevent collisions through space-time reservations.</span></p></div></div></li><li><div><div><p><span>Allocate tasks using optimization algorithms.</span></p></div></div></li><li><div><div><p><span>Detect and recover from deadlocks.</span></p></div></div></li><li><div><div><p><span>Simulate deterministic warehouse scenarios.</span></p></div></div></li><li><div><div><p><span>Benchmark algorithms using reproducible datasets.</span></p></div></div></li><li><div><div><p><span>Provide integration paths for ROS 2, Gazebo and Nav2.</span></p></div></div></li><li><div><div><p><span>Provide a dashboard for fleet monitoring and control.</span></p></div></div></li></ol><h2><span>1.3 Main capabilities</span></h2><div><div>
Area | Capability
-- | --
Pathfinding | A*, Dijkstra, Cooperative A*
Advanced MAPF | CBS, PIBT, LaCAM-inspired solver
Task allocation | Greedy and Hungarian assignment
Safety | Vertex and edge conflict prevention
Deadlock handling | Wait-for graph and SCC detection
Simulation | Deterministic nine-phase engine
Benchmarking | Moving AI datasets and experiment outputs
Robotics | ROS 2 and Gazebo source integration
Dashboard | React frontend and FastAPI backend

</div></div><div></div><p><span><span>FleetForge — Engineering coordinated autonomy, one robot at a time.</span></span></p><p><span>Documentation status: Based on the latest project progress report supplied in this conversation. Verify all commands, file paths and milestone claims against the current repository before publishing.</span></p>FleetForge Wiki







[neteon.ai](https://neteon.ai/blog/nuvo-10108gc-cuts-warehouse-amr-collision-rate-91-with-gpu-accelerated-3d-vision/?utm_source=chatgpt.com)


FleetForge — Multi-Robot Fleet Coordination and Autonomous Warehouse Simulation

FleetForge is an engineering platform for multi-agent pathfinding, warehouse fleet coordination, task allocation, conflict resolution, deterministic simulation, benchmarking and robotics integration.

Its goal is to explore how multiple autonomous robots can navigate shared warehouse environments safely and efficiently while coordinating tasks and responding to dynamic events.

Core simulation implemented
 ROS 2 / Gazebo runtime validation pending


1. Introduction
1.1 What is FleetForge?
Modern warehouses increasingly depend on autonomous mobile robots (AMRs) to transport goods, move inventory and coordinate logistics operations.

When several robots operate in the same environment, individual pathfinding is not enough. The system must also handle:
- Multiple robots competing for shared paths.
- Collision and edge-swap prevention.
- Task assignment and prioritization.
- Congestion and bottlenecks.
- Deadlock detection and recovery.
- Robot failures and dynamic obstacles.
- Performance measurement and reproducible experiments.
FleetForge addresses these engineering challenges through a modular fleet coordination architecture.
1.2 Core objectives
1. Develop reliable multi-agent pathfinding algorithms.
2. Coordinate multiple robots in shared warehouse environments.
3. Prevent collisions through space-time reservations.
4. Allocate tasks using optimization algorithms.
5. Detect and recover from deadlocks.
6. Simulate deterministic warehouse scenarios.
7. Benchmark algorithms using reproducible datasets.
8. Provide integration paths for ROS 2, Gazebo and Nav2.
9. Provide a dashboard for fleet monitoring and control.
1.3 Main capabilities
Area	Capability
Pathfinding	A*, Dijkstra, Cooperative A*
Advanced MAPF	CBS, PIBT, LaCAM-inspired solver
Task allocation	Greedy and Hungarian assignment
Safety	Vertex and edge conflict prevention
Deadlock handling	Wait-for graph and SCC detection
Simulation	Deterministic nine-phase engine
Benchmarking	Moving AI datasets and experiment outputs
Robotics	ROS 2 and Gazebo source integration
Dashboard	React frontend and FastAPI backend


2. System Architecture







[ekumenlabs.com](https://www.ekumenlabs.com/blog/?utm_source=chatgpt.com)


FleetForge follows a modular architecture separating planning, simulation, coordination, monitoring and physical robotics integration.
2.1 Architecture overview
#chatgpt-mermaid-_r_3jl_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_3jl_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3jl_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3jl_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_3jl_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3jl_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_3jl_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_3jl_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_3jl_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_3jl_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_3jl_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_3jl_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3jl_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3jl_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_3jl_ p{margin:0;}#chatgpt-mermaid-_r_3jl_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3jl_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3jl_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3jl_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_3jl_ .label text,#chatgpt-mermaid-_r_3jl_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3jl_ .node rect,#chatgpt-mermaid-_r_3jl_ .node circle,#chatgpt-mermaid-_r_3jl_ .node ellipse,#chatgpt-mermaid-_r_3jl_ .node polygon,#chatgpt-mermaid-_r_3jl_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_3jl_ .rough-node .label text,#chatgpt-mermaid-_r_3jl_ .node .label text,#chatgpt-mermaid-_r_3jl_ .image-shape .label,#chatgpt-mermaid-_r_3jl_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_3jl_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_3jl_ .rough-node .label,#chatgpt-mermaid-_r_3jl_ .node .label,#chatgpt-mermaid-_r_3jl_ .image-shape .label,#chatgpt-mermaid-_r_3jl_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_3jl_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_3jl_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3jl_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3jl_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_3jl_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_3jl_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3jl_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3jl_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3jl_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_3jl_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_3jl_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3jl_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3jl_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_3jl_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3jl_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_3jl_ .icon-shape,#chatgpt-mermaid-_r_3jl_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3jl_ .icon-shape p,#chatgpt-mermaid-_r_3jl_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_3jl_ .icon-shape .label rect,#chatgpt-mermaid-_r_3jl_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3jl_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_3jl_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_3jl_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_3jl_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_3jl_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_3jl_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_3jl_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3jl_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_3jl_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_3jl_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_3jl_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3jl_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_3jl_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_3jl_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3jl_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_3jl_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_3jl_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3jl_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_3jl_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3jl_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3jl_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3jl_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_3jl_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_3jl_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_3jl_ .node rect,#chatgpt-mermaid-_r_3jl_ .node circle,#chatgpt-mermaid-_r_3jl_ .node ellipse,#chatgpt-mermaid-_r_3jl_ .node polygon,#chatgpt-mermaid-_r_3jl_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_3jl_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_3jl_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_3jl_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_3jl_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3jl_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Robotics IntegrationFleetForge CoreDashboardROS 2 CoordinatorNav2Gazebo SimulationWarehouse ModelPathfinding AlgorithmsTask AllocationConflict ManagementDeterministic SimulatorMetrics and ExperimentsReact + TypeScript FrontendFastAPI BackendWebSocket CommunicationSQLite PersistenceUser / ResearcherOptional adapter





The diagram describes the intended integration architecture. The ROS 2/Gazebo path is source-integrated but has not yet passed runtime validation.
2.2 Architecture layers
1. Warehouse environment

Represents the warehouse as a weighted grid containing traversable cells, obstacles, shelves and operational locations.

2. Planning and optimization

Provides shortest-path algorithms, multi-agent planning, task allocation and route generation.

3. Coordination and safety

Manages reservations, movement proposals, conflict detection, deadlock handling and recovery.

4. Simulation engine

Executes the fleet in deterministic ticks and records performance metrics.

5. Application and robotics integration

Exposes fleet information through APIs and a dashboard, with optional ROS 2 and Gazebo integration.

3. Core Concepts
3.1 Warehouse representation
A warehouse is represented as a graph:
\[
G=(V,E)
\]

Where:
- \(V\) represents traversable warehouse cells.
- \(E\) represents valid transitions between adjacent cells.
FleetForge uses a grid-based warehouse representation.

Each cell has a type and movement cost.

The implementation supports seven cell types. Their exact semantics and costs should be taken from the warehouse model definitions.

The movement cost is based on the entered cell:
\[
w(u,v)=c(v)
\]

Where:
- \(u\) is the current cell.
- \(v\) is the destination cell.
- \(c(v)\) is the cost of entering the destination.
A positive minimum movement cost is required:
\[
c_{\min}>0
\]

3.2 Robot model
A robot is an autonomous agent operating in the warehouse.

Its responsibilities include:
- Maintaining its current position.
- Receiving tasks.
- Following planned routes.
- Reporting movement progress.
- Responding to obstacles and conflicts.
- Participating in recovery operations.
3.3 Task model
A task represents a transportation or operational requirement.

A typical task involves:
- Pickup location.
- Destination location.
- Assignment to a robot.
- Execution status.
- Completion tracking.
3.4 Reservations
Reservations prevent robots from occupying conflicting locations at the same time.

FleetForge uses:
- Vertex reservations.
- Edge reservations.
- Reverse-edge swap prevention.
- Goal-hold behavior.
These reservations are central to Cooperative A*.

4. Mathematical Foundations
This section explains the mathematical principles behind FleetForge.
4.1 A* Search
A* is an informed search algorithm that finds a minimum-cost path using an evaluation function.
\[
f(n)=g(n)+h(n)
\]

Where:
- \(g(n)\): cost from the start to node \(n\).
- \(h(n)\): estimated cost from node \(n\) to the goal.
- \(f(n)\): estimated total path cost.
For a four-connected grid, Manhattan distance is:
\[
h(n)=c_{\min}
\left(
|x_n-x_g|+|y_n-y_g|
\right)
\]

This heuristic is scaled by the minimum movement cost.

Under the implemented movement-cost assumptions, it is admissible and consistent.
4.2 Dijkstra's Algorithm
Dijkstra finds minimum-cost paths without a heuristic.
\[
d(v)=\min_{u\in N(v)}
\left[d(u)+w(u,v)\right]
\]

Dijkstra can be understood as A* with:
\[
h(n)=0
\]

It is useful as a shortest-path baseline.
4.3 Cooperative A*
Cooperative A* extends pathfinding into space and time.

Instead of representing a state only by position, it uses:
\[
s=(x,y,t)
\]

Where:
- \(x,y\): robot position.
- \(t\): simulation timestep.
Two types of reservations are maintained.

Vertex reservation

A robot cannot occupy a location already reserved by another robot at the same timestep.

Edge reservation

Two robots cannot traverse the same edge in opposite directions during the same transition interval.

For a transition:
\[
[t,t+1]
\]

The planner also supports waiting and goal-hold behavior.

Planning is prioritized: robots are planned sequentially against existing reservations.
4.4 Conflict-Based Search
Conflict-Based Search (CBS) is a two-level multi-agent pathfinding algorithm.

High-level search

Maintains a conflict tree whose nodes contain constraints and individual robot paths.

Low-level search

Replans an individual robot while respecting its assigned constraints.

The sum-of-costs objective is:
\[
SOC=\sum_{i=1}^{N}C_i
\]

Where \(C_i\) is the path cost of robot \(i\).

CBS optimality is conditional on the supported movement model, conflict definitions, low-level optimality and successful termination.
4.5 PIBT
Priority Inheritance with Backtracking (PIBT) coordinates agents through dynamic priorities.

When a robot cannot move because another robot occupies its desired location, priority can be inherited and alternative movements explored.

PIBT uses backtracking to resolve movement dependencies.

FleetForge does not claim general completeness or optimality for its PIBT implementation.
4.6 LaCAM-inspired solver
FleetForge includes a LaCAM-inspired solver.

It is important to distinguish this implementation from the full LaCAM0 algorithm.

The implementation does not claim to include LaCAM0's complete mechanisms, including rewiring, restarts and swap.
4.7 Task allocation
FleetForge calculates a robot-task cost using:
\[
\begin{aligned}
C(r,\tau)=&
w_d[D(r,p)+D(p,d)]\\
&+w_wW(r)+w_cK(p)-w_uP(\tau)
\end{aligned}
\]

Where:
- \(D(r,p)\): robot-to-pickup distance.
- \(D(p,d)\): pickup-to-destination distance.
- \(W(r)\): workload component.
- \(K(p)\): congestion component.
- \(P(\tau)\): task priority component.
- \(w_d,w_w,w_c,w_u\): weighting parameters.
The documented default weights are:
Parameter	Default
Distance	1.0
Workload	0.5
Congestion	2.0
Priority	1.0

FleetForge provides greedy and Hungarian assignment approaches.

The Hungarian method solves an assignment objective of the form:
\[
\min \sum_i\sum_j C_{ij}x_{ij}
\]

Subject to the assignment constraints implemented by the allocator.
4.8 Deadlock detection
FleetForge uses a wait-for graph.
\[
G_w=(R,E_w)
\]

Where:
- \(R\) is the set of robots.
- An edge \(r_i\rightarrow r_j\) indicates that robot \(r_i\) is waiting for robot \(r_j\).
Strongly connected components are identified using Kosaraju's algorithm.

A cyclic dependency can indicate a deadlock.

FleetForge then selects a robot to yield and attempts recovery through safe retreat and replanning.
4.9 Performance metrics
FleetForge evaluates fleet performance using metrics including:
Metric	Meaning
Makespan	Time required for the complete fleet execution
Sum of Costs	Total cost of individual robot paths
Success rate	Successful tasks relative to all attempted tasks
Throughput	Completed tasks over a measurement interval
Latency	Time taken to complete a task

Robot utilization is not currently implemented as a verified metric.

5. Pathfinding Algorithms







[nature.com](https://www.nature.com/articles/s41598-025-89549-1?utm_source=chatgpt.com)


FleetForge supports several planning strategies.
Algorithm	Purpose	Key characteristic
A*	Single-agent pathfinding	Heuristic-guided search
Dijkstra	Single-agent baseline	Uninformed shortest-path search
Cooperative A*	Multi-agent pathfinding	Space-time reservations
CBS	Multi-agent optimization	Conflict-tree search
PIBT	Multi-agent coordination	Priority inheritance
LaCAM-inspired	Multi-agent search	Inspired by LaCAM

All advanced solvers use a common algorithm interface and an independent solution validator.

The validator is important because an algorithm's output should not automatically be considered safe merely because the solver completed.

6. Simulation Engine
FleetForge uses a deterministic nine-phase simulation pipeline.







[simtool.com](https://simtool.com/article/gazebo-simulator-advanced-physics-based-robot-testing-in-virtual-environments/?utm_source=chatgpt.com)


6.1 Nine-phase lifecycle
#chatgpt-mermaid-_r_3k5_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_3k5_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3k5_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3k5_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_3k5_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3k5_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_3k5_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_3k5_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_3k5_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_3k5_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_3k5_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_3k5_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3k5_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3k5_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_3k5_ p{margin:0;}#chatgpt-mermaid-_r_3k5_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3k5_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3k5_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3k5_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_3k5_ .label text,#chatgpt-mermaid-_r_3k5_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3k5_ .node rect,#chatgpt-mermaid-_r_3k5_ .node circle,#chatgpt-mermaid-_r_3k5_ .node ellipse,#chatgpt-mermaid-_r_3k5_ .node polygon,#chatgpt-mermaid-_r_3k5_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_3k5_ .rough-node .label text,#chatgpt-mermaid-_r_3k5_ .node .label text,#chatgpt-mermaid-_r_3k5_ .image-shape .label,#chatgpt-mermaid-_r_3k5_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_3k5_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_3k5_ .rough-node .label,#chatgpt-mermaid-_r_3k5_ .node .label,#chatgpt-mermaid-_r_3k5_ .image-shape .label,#chatgpt-mermaid-_r_3k5_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_3k5_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_3k5_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3k5_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3k5_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_3k5_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_3k5_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3k5_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3k5_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3k5_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_3k5_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_3k5_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3k5_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3k5_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_3k5_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3k5_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_3k5_ .icon-shape,#chatgpt-mermaid-_r_3k5_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3k5_ .icon-shape p,#chatgpt-mermaid-_r_3k5_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_3k5_ .icon-shape .label rect,#chatgpt-mermaid-_r_3k5_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3k5_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_3k5_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_3k5_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_3k5_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_3k5_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_3k5_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_3k5_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3k5_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_3k5_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_3k5_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_3k5_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3k5_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_3k5_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_3k5_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3k5_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_3k5_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_3k5_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3k5_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_3k5_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3k5_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3k5_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3k5_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_3k5_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_3k5_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_3k5_ .node rect,#chatgpt-mermaid-_r_3k5_ .node circle,#chatgpt-mermaid-_r_3k5_ .node ellipse,#chatgpt-mermaid-_r_3k5_ .node polygon,#chatgpt-mermaid-_r_3k5_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_3k5_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_3k5_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_3k5_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_3k5_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3k5_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}EventsTasksPlanningProposalsValidationCommitProgressMetricsAdvanceNext tick





Phase	Responsibility
Events	Process environmental changes
Tasks	Process task assignments
Planning	Generate robot routes
Proposals	Collect movement intentions
Validation	Check movement safety
Commit	Apply accepted movements
Progress	Update task and robot state
Metrics	Record simulation measurements
Advance	Move to the next timestep

6.2 Determinism
The simulator is designed to provide reproducible execution.

It supports:
- Deterministic tick progression.
- Controlled event processing.
- Simultaneous accepted movement commits.
- Safety invariant checks.
- Snapshots.
- Deterministic restoration.
These features make debugging and benchmarking more reliable.

7. Conflict Management and Deadlock Recovery







[rmurai.co.uk](https://rmurai.co.uk/?utm_source=chatgpt.com)


Robots operating in shared environments can encounter conflicts.

FleetForge distinguishes between movement conflicts and deadlocks.
7.1 Conflict types
- Vertex conflict: multiple robots attempt to occupy the same cell.
- Edge conflict: incompatible traversal of the same edge.
- Swap conflict: robots attempt to exchange positions.
- Route conflict: planned paths overlap in a way that violates reservation rules.
7.2 Deadlock recovery workflow
#chatgpt-mermaid-_r_3kl_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_3kl_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3kl_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3kl_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_3kl_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3kl_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_3kl_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_3kl_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_3kl_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_3kl_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_3kl_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_3kl_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3kl_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3kl_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_3kl_ p{margin:0;}#chatgpt-mermaid-_r_3kl_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3kl_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3kl_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3kl_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_3kl_ .label text,#chatgpt-mermaid-_r_3kl_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3kl_ .node rect,#chatgpt-mermaid-_r_3kl_ .node circle,#chatgpt-mermaid-_r_3kl_ .node ellipse,#chatgpt-mermaid-_r_3kl_ .node polygon,#chatgpt-mermaid-_r_3kl_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_3kl_ .rough-node .label text,#chatgpt-mermaid-_r_3kl_ .node .label text,#chatgpt-mermaid-_r_3kl_ .image-shape .label,#chatgpt-mermaid-_r_3kl_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_3kl_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_3kl_ .rough-node .label,#chatgpt-mermaid-_r_3kl_ .node .label,#chatgpt-mermaid-_r_3kl_ .image-shape .label,#chatgpt-mermaid-_r_3kl_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_3kl_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_3kl_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3kl_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3kl_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_3kl_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_3kl_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3kl_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3kl_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3kl_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_3kl_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_3kl_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3kl_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3kl_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_3kl_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3kl_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_3kl_ .icon-shape,#chatgpt-mermaid-_r_3kl_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3kl_ .icon-shape p,#chatgpt-mermaid-_r_3kl_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_3kl_ .icon-shape .label rect,#chatgpt-mermaid-_r_3kl_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3kl_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_3kl_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_3kl_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_3kl_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_3kl_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_3kl_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_3kl_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3kl_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_3kl_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_3kl_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_3kl_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3kl_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_3kl_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_3kl_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3kl_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_3kl_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_3kl_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3kl_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_3kl_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3kl_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3kl_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3kl_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_3kl_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_3kl_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_3kl_ .node rect,#chatgpt-mermaid-_r_3kl_ .node circle,#chatgpt-mermaid-_r_3kl_ .node ellipse,#chatgpt-mermaid-_r_3kl_ .node polygon,#chatgpt-mermaid-_r_3kl_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_3kl_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_3kl_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_3kl_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_3kl_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3kl_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Robot cannot progressBuild wait-for graphDetect strongly connectedcomponentsDeadlock detected?Continue monitoringSelect yielding robotFind safe retreatReplan affected routesCheck safety invariantsRecovery successful?Resume simulationStop or guard repeatedrecoveryNoYesYesNo





7.3 Recovery safeguards
FleetForge includes:
- Route auditing.
- Atomic replanning.
- Wait-for graph analysis.
- SCC-based cycle detection.
- Yielder selection.
- Safe retreat.
- Recovery-loop guard.
The recovery-loop guard is configured with a limit of three according to the reported implementation.

8. Simulation Scenarios
FleetForge currently documents six built-in scenarios.
Scenario	Purpose
single_robot	Basic robot movement
shared_intersection	Shared-path coordination
congested_warehouse	High traffic and congestion
dynamic_obstacle	Environmental changes
deadlock_recovery	Deadlock detection and recovery
robot_failure	Robot failure handling

These scenarios provide repeatable conditions for testing different parts of the fleet coordination system.

9. Datasets and Benchmarking
FleetForge integrates Moving AI benchmark datasets.
9.1 Dataset support
The integration includes:
- .map parsing.
- .scen parsing.
- Dataset registry.
- Terrain policies.
- Movement compatibility.
- Deterministic instance generation.
- Provenance and checksums.
9.2 Benchmark workflow
#chatgpt-mermaid-_r_3kv_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_3kv_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3kv_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3kv_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_3kv_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3kv_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_3kv_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_3kv_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_3kv_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_3kv_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_3kv_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_3kv_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3kv_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3kv_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_3kv_ p{margin:0;}#chatgpt-mermaid-_r_3kv_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3kv_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3kv_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3kv_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_3kv_ .label text,#chatgpt-mermaid-_r_3kv_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3kv_ .node rect,#chatgpt-mermaid-_r_3kv_ .node circle,#chatgpt-mermaid-_r_3kv_ .node ellipse,#chatgpt-mermaid-_r_3kv_ .node polygon,#chatgpt-mermaid-_r_3kv_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_3kv_ .rough-node .label text,#chatgpt-mermaid-_r_3kv_ .node .label text,#chatgpt-mermaid-_r_3kv_ .image-shape .label,#chatgpt-mermaid-_r_3kv_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_3kv_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_3kv_ .rough-node .label,#chatgpt-mermaid-_r_3kv_ .node .label,#chatgpt-mermaid-_r_3kv_ .image-shape .label,#chatgpt-mermaid-_r_3kv_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_3kv_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_3kv_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3kv_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3kv_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_3kv_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_3kv_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3kv_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3kv_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3kv_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_3kv_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_3kv_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3kv_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3kv_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_3kv_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3kv_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_3kv_ .icon-shape,#chatgpt-mermaid-_r_3kv_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3kv_ .icon-shape p,#chatgpt-mermaid-_r_3kv_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_3kv_ .icon-shape .label rect,#chatgpt-mermaid-_r_3kv_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3kv_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_3kv_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_3kv_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_3kv_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_3kv_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_3kv_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_3kv_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3kv_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_3kv_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_3kv_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_3kv_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3kv_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_3kv_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_3kv_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3kv_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_3kv_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_3kv_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3kv_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_3kv_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3kv_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3kv_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3kv_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_3kv_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_3kv_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_3kv_ .node rect,#chatgpt-mermaid-_r_3kv_ .node circle,#chatgpt-mermaid-_r_3kv_ .node ellipse,#chatgpt-mermaid-_r_3kv_ .node polygon,#chatgpt-mermaid-_r_3kv_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_3kv_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_3kv_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_3kv_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_3kv_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3kv_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Select DatasetLoad Map and ScenarioConfigure AlgorithmExecute ExperimentValidate SolutionCalculate MetricsExport ResultsJSON / CSV / SVG





9.3 Reproducibility
Each experiment should preserve:
- Dataset identity.
- Scenario identity.
- Algorithm configuration.
- Random seed where applicable.
- Execution limits.
- Result metrics.
- Failure and timeout information.
A timeout must not be treated as proof that a solution does not exist.

10. ROS 2 and Gazebo Integration







[docs.robotic-suite.advantech.com](https://docs.robotic-suite.advantech.com/zh/docs/Tutorial/ros/gazebo/?utm_source=chatgpt.com)


FleetForge includes source-level integration for ROS 2 and Gazebo.
10.1 ROS 2 packages
The reported packages include:
- fleet_interfaces
- fleetforge_ros_adapter
- fleet_coordinator
- robot_agent
- fleet_bringup
10.2 Interfaces
The integration defines messages, services and actions for fleet communication.

Examples include:
- RobotStatus
- FleetTask
- FleetRoute
- FleetEvent
- GetFleetStatus
- PauseRobot
- ResumeRobot
- ExecuteFleetTask
10.3 Gazebo integration
The Gazebo source includes:
- Warehouse worlds.
- Robot models.
- Shelves and pallets.
- Barriers.
- Sensors.
- Bridge configuration.
- Nav2 parameters.
- Launch files.
10.4 Validation status
Runtime validation pending
The source integration has been implemented, but actual ROS 2 and Gazebo runtime validation remains outstanding.

Required validation includes:
1. ROS 2 workspace build.
2. Gazebo world loading.
3. Robot spawning.
4. LiDAR and odometry verification.
5. Nav2 navigation.
6. Coordinator integration.
7. Multi-robot execution.
8. Collision monitoring.
9. Dynamic obstacle handling.
10. Scenario execution.

11. FleetForge Command Center







[seer-robotics.ai](https://seer-robotics.ai/software/Meta?utm_source=chatgpt.com)


The Command Center provides a visual interface for monitoring and controlling fleet operations.
11.1 Technology stack
Component	Technology
Frontend	React
Language	TypeScript
Build tool	Vite
Styling	Tailwind CSS
Backend	FastAPI
API validation	Pydantic
Real-time updates	WebSockets
Persistence	SQLite

11.2 Dashboard functionality
The implemented source includes interfaces for:
- Fleet overview.
- Warehouse visualization.
- Robot monitoring.
- Task management.
- Route visualization.
- Event monitoring.
- Simulation controls.
- Metrics and analytics.
- Experiment management.
- JSON and CSV export.
- Settings.
11.3 Adapter architecture
The dashboard separates simulation execution from its API through adapters.

CoreSimAdapter

Connects the dashboard to the Python simulation engine.

RosGazeboAdapter

Provides an optional ROS/Gazebo integration path.
11.4 Validation status
End-to-end validation pending
Backend route enumeration and imports have been checked according to the latest reported progress. Full dashboard runtime validation, frontend typechecking and browser automation remain outstanding.

12. Testing and Quality
Testing is essential for a multi-agent system because incorrect coordination can lead to unsafe movement.
12.1 Current reported test status
910 / 910
Python tests passing
Unit tests

753

Integration tests

157


Ruff linting
Passed

Ruff formatting
Passed

Reported local verification; not a CI result.
12.2 Validation levels
Component	Current status
Python core	Implemented and tested
Simulation	Implemented and tested
MAPF algorithms	Implemented and tested
Dataset integration	Implemented and tested
ROS 2	Source complete; runtime pending
Gazebo	Source complete; physics validation pending
Dashboard backend	Source complete; end-to-end validation pending
Dashboard frontend	Source complete; typecheck and automated tests pending


13. Installation and Development
FleetForge has separate installation tracks for its components.
13.1 Requirements
- Python 3.12 or newer.
- Git.
- Node.js for the dashboard frontend.
- ROS 2 Jazzy and Ubuntu 24.04 for the ROS integration.
- Gazebo and compatible ROS bridge packages for robotics simulation.
13.2 Core development
Clone the repository:
git clone https://github.com/chanukyareddygopala07/FleetForge.git
cd FleetForge


Create a virtual environment:
python3 -m venv .venv
source .venv/bin/activate


Install the core package using the repository's verified project configuration:
pip install -e .


Run tests:
pytest


Run quality checks:
ruff check .
ruff format --check .


For dashboard and ROS 2 installation, follow the corresponding repository setup guides rather than assuming the core installation includes those dependencies.

14. Contributing
FleetForge welcomes contributions involving:
- Multi-agent pathfinding.
- Warehouse simulation.
- Task allocation.
- Deadlock detection.
- Benchmarking.
- ROS 2 integration.
- Dashboard development.
- Testing and documentation.
14.1 Contribution workflow
1. Fork the repository.
2. Create a focused feature branch.
3. Run the existing test suite.
4. Implement a clearly scoped change.
5. Add regression tests.
6. Run linting and formatting.
7. Document relevant algorithmic assumptions.
8. Submit a pull request.
14.2 Engineering principles
Contributors should prioritize:
- Deterministic behavior.
- Reproducible experiments.
- Independent solution validation.
- Clear mathematical assumptions.
- Backward compatibility.
- Honest benchmark reporting.
- Separation between core logic and optional robotics dependencies.
See CONTRIBUTING.md for the complete contribution process.

15. Roadmap
The following summarizes the reported milestone progression. Source completion does not automatically mean runtime validation.
Milestone	Description	Reported status
M1	Grid and pathfinding foundation	Complete
M2	Cooperative A*	Complete
M3	Task allocation	Complete
M4	Conflict and deadlock management	Complete
M5	Deterministic simulator	Complete
M6	Moving AI datasets	Complete
M7	Advanced MAPF algorithms	Complete
M8	ROS 2 integration	Runtime pending
M9	Gazebo integration	Runtime pending
M10	Command Center	Runtime pending
M11	Final integration and release	Not started

Remaining engineering priorities
1. Validate the dashboard end-to-end.
2. Add frontend unit tests and Playwright E2E tests.
3. Validate ROS 2 packages on Ubuntu 24.04.
4. Validate Gazebo physics and multi-robot scenarios.
5. Complete M11 integration and release gates.
6. Establish an approved project license.

16. Glossary
Term	Definition
AMR	Autonomous Mobile Robot
MAPF	Multi-Agent Path Finding
A*	Heuristic-based pathfinding algorithm
CBS	Conflict-Based Search
PIBT	Priority Inheritance with Backtracking
SOC	Sum of Costs
Makespan	Total time for a complete execution
SCC	Strongly Connected Component
ROS 2	Robot Operating System 2
Nav2	ROS 2 Navigation Stack
Gazebo	Robotics simulation platform
Odometry	Estimation of robot movement
Deadlock	A state where agents cannot make progress due to cyclic dependencies
Reservation table	Structure recording occupied space and time intervals


17. License and Attribution
The project license is pending an explicit owner decision. Until an approved LICENSE file is present, users should not assume that the repository is licensed for unrestricted reuse.

Moving AI datasets and other third-party resources must retain their respective attribution and licensing requirements.

18. Documentation Index
Documentation	Purpose
README.md	Project introduction
CONTRIBUTING.md	Contribution guidelines
docs/M10_DASHBOARD_ARCHITECTURE.md	Dashboard architecture
docs/M10_INTERFACE_SPECIFICATION.md	Dashboard interfaces
docs/M10_SETUP_GUIDE.md	Dashboard setup
docs/M10_TESTING.md	Dashboard testing documentation
docs/	Additional engineering documentation


FleetForge — Engineering coordinated autonomy, one robot at a time.

Documentation status: Based on the latest project progress report supplied in this conversation. 