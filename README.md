# Task 7: Monitor System Resources Using Netdata

This repository contains my submission for **Task 7** of the Data Analyst Internship.

## Objective
Install Netdata and visualize system and app performance metrics using Docker.

## Steps Followed
1. Installed Docker on Ubuntu.
2. Pulled and ran the Netdata container:
   ```bash
   docker run -d --name=netdata -p 19999:19999 netdata/netdata
   ```
3. Accessed the dashboard at [http://localhost:19999](http://localhost:19999).
4. Explored CPU, memory, disk, and Docker container metrics.
5. Captured screenshots of the dashboard.

## Screenshots
Below are the screenshots showing my Netdata dashboard and system metrics.

![Dashboard 1](netdata-dashboard-1.png)
![Dashboard 2](netdata-dashboard-2.png)
![Dashboard 3](netdata-dashboard-3.png)
![Dashboard 4](netdata-dashboard-4.png)

## How to Run
To run Netdata on your machine:
```bash
docker run -d --name=netdata -p 19999:19999 netdata/netdata
```
Then open `http://localhost:19999` in your browser.

