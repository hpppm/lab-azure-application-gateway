# Azure Application Gateway Lab

## Goal
Route web traffic to different backend servers based on the URL path using Azure Application Gateway.

## What I Did
- Created a virtual network with a dedicated Application Gateway subnet
- Deployed two backend virtual machines
- Deployed an Application Gateway (Standard V2) with a static public IP
- Created separate backend pools for images and videos
- Configured HTTP backend settings on port 80
- Built a path-based routing rule (/images/* and /videos/*)
- Tested both paths in a browser through the gateway public IP

## Evidence
See `artifacts/azure-application-gateway-lab.pdf` for screenshots, commands, and results.

## Skills Demonstrated
- Layer 7 load balancing
- URL path-based routing
