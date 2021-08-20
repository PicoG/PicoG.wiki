These are some thoughts (from Jim) about the 0.1 user interface:

## **G Web Development Software** (or "G Web") Terminology and User Experience

*   **G Web** uses the term "A**pplication**" (subtype "Web Application") for the collection of VIs that get built into a webpage (html + javascript + VIA)
*   A G Web Application is defined in a .gcomp file that specifies one or more gwebvi's and gvi's to include in the Application (one or more gwebvi's can be top-level).
*   Users **Build**, **Run**, and **Debug** their G Web Application from the gcomp's Window/Tab and its Document pane.

## PicoG only Works with a Subset of G Web (what's different and notable)

PicoG is different from G Web's normal workflow of creating VIs that run in a browser (Front Panels that render as HTML and code that runs in JavaScript, in the browser).  Here are a list of key differences and considerations:

PicoG Has

*   **No Front Panel User Interface**
    *   PicoG applications will not have any Front Panel user interface
    *   Instead, you will use the serial ports, digital and analog I/O,  LED, SPI/I2C, and peripherals to interact with users and the outside world
*   **Limited Memory for your Application**
    *   There is only 256K of RAM on the RPi Pico, which means that you'll be creating smaller applications that you might on larger targets and systems.
*   Library of PicoG VIs - GPIO, STDIO, and System APIs
    *   GPIO - General Purpose I/O (GPIO) which are basically flexible digital I/O lines. The LED is typically a specific GPIO address.
    *   STDIO - lets you read and write on the serial port
    *   SYSTEM
        *   lets you read how much memory is used/available
        *   read the board unique hardware id
        *   and more...
*   **No Networking or Internet Connectivity** -- the RPi Pico does not have a network interface. However, you could [interface with an external WiFi board over the serial port](https://learn.adafruit.com/quickstart-rp2040-pico-with-wifi-and-circuitpython). There are [lots of great examples online](https://www.google.com/search?q=rpi+pico+wifi) that describe ways of doing this.
*   **Floating Point Support (yet)** \-- we're working on it, but left it out to save RAM for your programs.
*   **No JavaScript Language Interface (JSLI)** **node support**
    *   This feature of GWeb allows you to add JavaScript code into a node on the block diagram - it's not supported in PicoG
    *   PicoG doesn't run inside of a JavaScript engine -- it's firmware written in C++ and compiled for the RPI Pico.

## PicoG Terminology

*   **Deploy** - PicoG allows you to **"deploy"** a G Web Application to an **RPi Pico** (RP2040 microcontroller) board.
*   **Device** (or **Target**) - the location to which PicoG will deploy the application.
*   **Compatible**
    *   PicoG must be compatible with the device (or target) to deploy applications
    *   An application must be compatible with the features of PicoG (and the target device) in order to be deployed.
    *   The Application can only use G functions and VIs compatible with PicoG and the deployment **Target** / **Device**.
*   **Errors**
    *   **Out of Memory** - The Application can't be too large in size (memory usage) for the target device.

## PicoG Use Cases

*   Multiple Devices and Applications
    *   Generally a user will have one or more Applications they are working on and may have one or more Devices to which they are Deploying.
    *   For each application being watched the user should be allowed to select the target device's Type (e.g. "RP2040") and Location (e.g. "COM3")
*   **Watching an Application**
    *   PicoG allows a user to **Watch** one or more applications, so that when an application is built in G Web, it can be easily (re)deployed to a device.
*   **Deployment Options - settings**
    *   **Run on Deploy** - this specifies that the application should be run right after deploying it (maybe this should be the default)
    *   **Run at Startup** / **Save to Flash** - right now these are convolved together
*   Actions on a Device / Application
    *   **Erase Startup Application** - This action erases startup application from the device's flash
    *   **Deploy Application** - This sends the application down to the device, along with the desired settings
*   **(Re)Build -** Allows the user to (re)build the intermediate files created by PicoG for the application on the target device, which is helpful in the case that a target device is not defined or the user does not wish to deploy it when it is built in G Web.
*   Device Setup
    *   Select a Device Type - e.g. RP2040 (the only device we have right now)
    *   Select a Location - e.g. COM3 serial port
    *   Download Firmware - The user will need to download PicoG firmware (picog.uf2) to the target device, in order to deploy applications to it.
    *   Check Firmware Version - The user will need to know what version of PicoG firmware is installed on the device.

## PicoG User Experience

### Overview

*   The PicoG User Interface runs minimally (e.g. as a toolbar floating at the top of the screen)
    *   It's minimally visible to enable a user to easily deploy/monitor applications to/on a PicoG compatible target device.
*   It is basically a table showing:
    *   Application Name (G Web Application Name)
    *   Build Date/Time
        *   This will be both the GWeb and PicoG target build date (since we will auto-build for the target behind the scenes)
        *   If build timestamp is less than 12 hours ago, only show the time and not the whole date.
        *   New Build (tells user it has yet been deployed) -- can be a flag that states whether it's ever been deployed (to the best of PicoG's knowledge) or stored behind the scenes as Deployed Date.

### Collapsed and Expanded View

*   In collapsed view PicoG allows the user to see the one application most recently built in GWeb and/or deployed by PicoG
    *   It's basically the expanded view, collapsed into a single row.
*   In expanded view PicoG allows the user to see all the applications being watched by PicoG.
    *   It allows removing applications from the list, changing their settings, and performing device actions (deploy application, abort application, open serial terminal, etc.)

### Application List View

*   The user can add a new application to the list (and remove them)
    *   Note that this list should persist when PicoG is exited and restarted -- it doesn't as of Aug 20, 2021.
*   Each application in the list can optionally have
    *   a target device type - for building the PicoG intermediate files (processing the VIA) every time the G Web application is rebuilt
    *   a target device location - for deploying the application
    *   auto-deploy checkbox - a setting that causes the software to auto-deploy to the target device (if defined -- this option is disabled if the location is not specified)
        *   Note: We need to avoid case where two different applications try to auto-deploy to the same hardware
*   An application can be added to the Application List list more than once, to allow the same application to be deployed to more than one target at a time.

### Device List View (later?)

*   Not sure if we want to have this right now, but it might be nice in the future to have a Device list
*   Device Attributes
    *   Device Type
    *   Board Unique Hardware ID
    *   PicoG Firmware Version
    *   Startup Application Information (Application Checksum, Build Date, Application Name, etc.)
*   View/Install/Upgrade PicoG Firmware for compatible devices