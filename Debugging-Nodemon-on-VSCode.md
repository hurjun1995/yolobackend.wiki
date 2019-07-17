For debugging Nodemon on VSCode, replace launch.json(setting of debugging) with this script:

    "version": "0.2.0",
    "configurations": [
        {
            "type": "node",
            "request": "attach",
            "name": "Node: Nodemon",
            "restart": true,
            "protocol": "inspector"
        }
    ]