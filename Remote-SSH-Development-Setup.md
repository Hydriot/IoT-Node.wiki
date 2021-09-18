# Configure Development remotely over SSH


## Basic SSH Setup


## One-click connectivity


## X11 Display Redirection

* Install a local X11 display server ([VcXsev](https://sourceforge.net/projects/vcxsrv/))
* Run the X11 server locally (enable incoming firewall restrictions)
* Open the VS Code Remotely and Edit the Launch Configuration (Cntr+D) and add the ENV Display Destination (Your IP)

> {
> 	"version": "0.2.0",
> 	"configurations": [
> 		{
> 			"name": "Python: Current File",
> 			"type": "python",
> 			"request": "launch",
> 			"program": "${file}",
> 			"console": "integratedTerminal",
> 			"env": {
> 				"DISPLAY": "10.0.0.11:0.0"
> 			},
> 		}
> 	]
> }


