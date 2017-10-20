This guide will explain the rudimentary steps how to install and use the visualizer

# Installation

1. Install nodejs

2. Run the visualizer with (in the forwardsocketdata folder)
´nodejs index.js´

3. See <Usage>

# Usage

The visualizer implementation is in forwardsocketdata folder. This visualization tool offers 3 GUIs:

## 1. Live simulation visualization (near real-time)

Browse to http://localhost:8080 in your favorite webbrowser (Chrome seems to work best with large datasets).

In the visualizer the top table shows general configuration parameters, total channel traffic and total packet loss in the network.

Bottom table shows measured statistics either for each node or average metric values for all nodes.

Topology map in top left corner shows nodes in the network. Each node can be selected; metrics in bottom tables and charts are shown for the selected node. 

If no node is selected (click on the white part of the canvas), average values and standard deviations for all nodes are shown in tables and on charts.

The header of the bottom table is either "Node X" or "All nodes", depending on the currently (un)selected node. Each row of the bottom table can be selected and a chart showing the change of the selected metric over simulation time for selected node (or average value and std.dev. for all nodes) is shown below the table.

The bottom table showing node statistics has several dropdown headers (General, Performance, Transmission, Reception, TCP, AP Packet scheduling, Application, Drop Reasons at station and Drop Reasons at AP). Each of those headers hide non-relevant parameters for the run simulation. For example, TCP statistics are irrelevant for simulations with UDP traffic, so the TCP statistics are hidden).

## 2. Comparison of saved simulations (offline)
## 3. Analysis and plotting

# Organisation overview
* forwardsocketdata: Source code in Typescript for the visualizer containing both nodejs webserver (to host and forward the socket data received from simulations) and the client source.

* SimulationBuilder: Source code in C# for combining multiple simulation parameters into a long list of simulations and running them. They can be ran locally or distributed over multiple servers with --host and --slave parameters.

* docs: Contains various documentation and illustration used in paper or reports.

* results: Contains the various csv analysis results compiled from all the simulations from a batch.

* setup: Contains the installation and bootscript for servers on the iMinds wall server. Adding the bootscript in the nodes in jFed will automatically install everything if things are missing and run the SimulationBuilder in slave mode.

* simulations: contains scripts to run simulations in batch

  * custom: contains custom simulations that are all run in parallel
      * startnodes.sh: starts 50 visualization webservers as endpoints for the various simulations started by runsimulations.sh
      * runsimulations.pl: Combines each .conf file with the common.conf file and starts the simulation. Each simulation will connect to a different visualizer webserver.
   
  * ipcamerabatch, firmwarebatch, sensorbatch: contains config and scripts to run the batch. The run.sh will compile all combinations and start the WCF host. It should be run on the host mentioned in the bootscript so each slave can connect and receive simulation jobs from the WCF service.

  * analyzebatch.pl will read out all nss files from the specified folder and extract the config parameters and the latest node statistics (avg, q1, median, q3, min, max). This resulting csv file can be opened in the analyzecsv.html page on the visualizer.