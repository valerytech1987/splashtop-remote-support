<h1 align="center">Splashtop Remote Support - Remote Helpdesk and Unattended Access for Windows 10/11</h1>

<p align="center"><i>Splashtop Remote Support is a remote access and support application from Splashtop that lets IT staff and managed service providers reach Windows computers without asking users to do anything first. It is used by helpdesk technicians who fix machines they cannot touch and by providers who look after dozens or hundreds of endpoints at once.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0a65c2?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Splashtop Remote Support on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://valerytech1987.github.io/splashtop-remote-support/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Splashtop Remote Support

Splashtop Remote Support is a commercial remote monitoring and support product made by Splashtop, a company that has focused on remote desktop and remote support software since 2006. It sits in the same general category as TeamViewer and LogMeIn Central, but it positions itself on lower licensing cost and simpler per-endpoint pricing, and it uses the same underlying streaming engine as the rest of the Splashtop line rather than a separate protocol stack.

The program was built for the everyday work of an IT helpdesk or a small managed service provider: connecting to laptops that are already handed out, reaching servers and kiosks that no one is sitting in front of, and doing it repeatedly without exchanging invitation codes each time. On Windows it runs as a background agent that registers the machine with the Splashtop account, so the endpoint appears in a technician's list even when the user is away from the desk. It coexists with existing Windows administration tools rather than replacing them, and it is meant to be the remote viewing and control layer rather than the inventory or ticketing system.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 version 1809 or later | Windows 11, current release |
| CPU | 1.6 GHz dual-core | 2.4 GHz quad-core or better |
| RAM | 2 GB | 8 GB |
| Network | 5 Mbps download and upload | 15 Mbps or higher, wired where possible |
| Storage | 500 MB free disk space | 2 GB free disk space |
| Accounts | Splashtop account with a Remote Support subscription | Subscription sized to the endpoint count |

## What It Does

* Connects to a Windows machine unattended through a background agent that keeps the endpoint registered with the account.
* Streams the remote screen to a viewer window and forwards keyboard and mouse input back to the endpoint.
* Copies files in either direction through a file transfer panel while the session is open.
* Sends documents from the remote machine to a printer attached to the technician's computer.
* Wakes sleeping endpoints over the local network when Wake-on-LAN is enabled on the target machine.
* Shares the screen or a single window with the remote user for walk-throughs and handovers.
* Records sessions to a local folder for later review or as part of a support record.

## Why It's Useful

The most common case is a laptop that has been handed to an employee and now has a problem the employee cannot describe clearly. Without something like this you end up talking someone through their own machine over the phone, guessing at what is on screen. With the agent already installed, the technician opens the endpoint list, clicks the machine, and is looking at the actual desktop within a few seconds. That saves the back-and-forth and it also means the fix happens on the real machine rather than on a description of it.

Servers, point-of-sale terminals, and shared workstations are the second case. These machines sit in a closet or behind a counter, often with no logged-in user, and a technician cannot rely on anyone being present to accept a connection. Unattended access solves that by letting the agent hold the connection details so the endpoint can be reached whenever it is powered on. For a small provider managing several client sites, that is the difference between driving out to each location and working through the list from the office.

There is also a quieter benefit in keeping a session record. When something breaks twice in the same way, being able to go back through a recorded session or a transfer log helps show what was changed and when, which matters when the person who called you in wants an account of the work.

## Getting Started

1. Install the Splashtop Remote Support agent on the endpoint by running the installer from the Splashtop web console and completing the setup prompt.
2. Sign in to the Splashtop web console at my.splashtop.com with the account tied to your subscription.
3. Confirm the endpoint appears under the Computers tab and that its status reads Online.
4. Open the agent's Settings on the endpoint, go to the Security section, and set an access code so unattended connections are protected.
5. Click the endpoint in the console and choose Connect to open your first remote session, then close it from the session toolbar to confirm the connection works both ways.

## Common Tasks

**Reach an unattended server after hours.** Open the Computers tab, find the server by name, and click Connect. The session opens without any action on the remote end because the agent is already running there. If the machine is asleep, enable Wake-on-LAN on the target and use the wake option before connecting.

**Push a patch installer to a user's laptop.** Start a session, open the File Transfer panel, and drag the installer from your local pane to the remote desktop. Run it through the remote session and confirm the install completed before closing.

**Print a document from the remote machine on your office printer.** Begin the session, open the remote application and choose Print, then select the Splashtop remote printer from the print dialog. The job is redirected to a printer installed on your own computer.

**Walk a user through a setting on their own screen.** Use the screen sharing option rather than full control so the user keeps the mouse. Point at the relevant menu with the annotation tools and let them click through the change themselves.

## FAQ

### Does the endpoint need a user logged in for unattended access to work?

No. The agent runs as a Windows service, so the machine can be reached at the login screen or with no session open at all, provided the endpoint is powered on and connected to the network.

### Can I limit which technician accounts can reach a given endpoint?

Yes. Endpoint access is controlled from the web console, where you assign computers to technician accounts or groups. A technician only sees the endpoints that have been shared with them.

### What happens to a session if the network drops mid-transfer?

The viewer attempts to reconnect to the agent automatically for a short period. File transfers that were interrupted are not resumed, so it is worth re-running a large copy after the connection returns.

### Does it work through a corporate firewall without opening inbound ports?

The agent makes an outbound connection to Splashtop's relay infrastructure, so no inbound firewall rule is needed on the endpoint. On restrictive networks you may need to allow the Splashtop domains through the outbound proxy.

## Notes

Splashtop and Splashtop Remote Support are trademarks of Splashtop Inc. This page is an independent description written for Windows users and is not published by or affiliated with Splashtop. Feature availability and system requirements may change between releases; check the vendor's documentation for the version you install.