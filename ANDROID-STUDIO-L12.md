# MITM TOOL - FRIDA

## NETWORK TRAFFIC INTERCEPTION (IN ANDROID)

- FRIDA

  - MITM Proxy Tool 

    > Open-Source Tool provides both Command line Interface and Web Interface.
    >
    > Captures traffic during the communication process between the Client (App) and the Server.

  - Used to Disable the Pinning Check happening in the Application.

  - Does SSL on Pinning stuffs.

  - Certificate Checking / Verification.

  - Manipulates a Function in the Memory.

  - We can Instrument a Function inside a Memory.

  - Change Arguments and also the Return Values from a Function

  - This can also be changed during the Run-Time (It always works during Run-Time).

> `Network Connection / Requests Created` ----> `Over HTTPS` ----> `OS Level Function` ----> `Check for verification` of the Certificates
>
> Like it Grabs the Certificate and verifies it with the Certificates that are already present / stored in the OS.
>
> --- If Certificates -----> `Doesn't Match` -----> `Displays Warning Message`

To BYPASS the OS Level Check, We need to generate a Certificate with a Proxy Tool (MITM) and that we have to install it in the Android OS (The App itself Checks).

### COMMANDS

- Commands to be Followed in a Terminal

  - `pip3 install mitmproxy`

    > If Python is already installed in the device
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/da09d379-1a3f-41d8-ba5a-2a5a3f0b810a)
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/72bc5ea9-1131-4ca4-a52e-3e138d91fabf)

  - `env LAND=utf-8 mitmproxy -h`

    > **-h** ----> Displays the options / flags available 
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/e81c635e-e02d-4eb8-8cd9-864a6502a95c)
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/1bb3dd91-2489-4088-8d88-3840d50a0407)

  - `ifconfig`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/acfbdb69-c239-44a3-a4c9-4367cbcc4467)

  - `mitmweb`

    > Starts and Generates the Listening Port and the Web Server Listening Link, Click and Open
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/be8bb24d-caf4-4fe2-bb46-11471d8904a3)
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/ba50523b-05fe-4aa7-bc8d-fb7df7e66a63)

  - 


![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/98919a80-d4d7-422a-8e8a-d209a3baf7d1)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/41a0dab7-abc9-4033-83c9-bb36ddc22e7d)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/1924c7a9-7025-4293-8c10-c6c00de65a86)







































































