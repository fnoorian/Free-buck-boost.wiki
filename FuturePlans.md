## Project 1

Finalizing the current system.
- [ ] Checking individual units
- [ ] Adding Relay controller
- [ ] Finishing charger algorithm

## Project 2

A Linux based manager using Raspberry Pi

Overall view:

1. Every few seconds, reads state of 
  - battery
  - solar panel
  - grid and load power, temperature, other stuff

   using the current Python API and store in local database (averaging to reduce data size)

1. Every 15 minutes
  - upload the status through a web-service to cloud
  - Ask server for optimal battery schedule for n-steps ahead, update local database
  - Get load profile, add to local database
  - Set optimal battery and load power based on local database

## Project 3
A Wifi manager using ESP2866 and I2C
 - send command over I2C / or read from I2C device
 - Write driver similar to the current Python json/serial driver
 - Implement Raspberry code (project 2) in Lua

## Project 4
Improve FreeChargeController's board layout.
Original schematic and layout can be found here: http://www.freechargecontroller.org/#Version_4.04