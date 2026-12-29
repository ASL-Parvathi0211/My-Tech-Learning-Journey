# Advanced Windows 10 Management and Utilities
## Policy Management
  - Policy management applies rules for passwords, password retries, allowed programs, and other settings specific to the machine or group.

- How do I access policy management?
  - Type "group policy" in the taskbar search box. The Edit Group Policy control panel option displays. Click Open.
  - Select the User Configuration settings to view its details and edit policy settings. Windows automatically schedules processes and allocates resources, most of the time, uneventfully. Sometimes, though, a task might stall, and you need to end the task and stop the process.
  - Open Windows Task Manager to view apps and their background processes. When you locate the troublesome software or process, select End Task to stop the process.

- Interface/computer management
  - Perhaps you want to verify the installation and performance of a new hard drive or that the computer recognizes memory or recognizes another computer component. such as an add-on card, which includes interfaces.
  - In the Windows Taskbar field, type “device manager."
  - Select Open to launch the Device Manager app. Scroll the list, and you'll see the computer's hardware, components, and interfaces, such as the Intel Management Engine Interface number 1.
  - Double-click to view the interface's properties. Here, on the General tab, you can confirm that the interface is working properly.
  - You can also view events. Evaluate resources. Set power management options. Update driver software, which works with the computer for external capabilities.
  - Update firmware, which is "onboard" device software, and view additional device details.

## Memory Management
  - Windows uses RAM for frequent memory tasks and virtual memory for less-frequent tasks. If the computer's performance is slow or the computer is displaying “low on virtual memory” errors, it's time to take action.

- Installed RAM hardware:
  - To evaluate memory performance based on the installed RAM hardware, open Task Manager and view the memory resource usage. If needed, run the Windows Memory Diagnostic.
  - Sometimes an installed program needs more virtual memory. To manage virtual memory, select Settings and About. Then begin typing the word performance. Select the option to "Adjust the appearance and performance of Windows." The
  - Performance Options window displays. In the Virtual Memory section, select Change. In most instances, Windows automatically adjusts virtual memory. If you do find that you need to adjust virtual memory, such as for a memory-intensive application, this is the Windows operating system location where you can adjust those settings.

- Service Management
  - Service management automatically handles background tasks. However, sometimes a program just won't close, or perhaps you see a program using so much memory that other programs can't run. Service management enables you to troubleshoot and manage these situations.
 - Capabilities include:
    - stopping the service.
    - Restarting the service.
    - Running a program.
    - Taking no action and restarting the computer.

- Driver Configuration
  - Drivers are software components that enable communications between the operating system and the device. If a device suddenly stops working, aside from a power issue or other hardware issue, it's possible that the driver is outdated.
  - Perhaps a printer suddenly stopped working because the printer needs a new driver to communicate with the computer. To update or configure a new driver, access Windows Device Manager.
  - Locate your device and right-click to view the device's details.
  - If needed, select Update Driver.

- Utilities
  - Utilities help you administer and manage the operating system.
  - Windows Diagnostics locates hardware memory errors.
  - Windows Performance Monitor provides performance details for processes, applications, and hardware.
  - Windows Event Viewer provides detailed activity logs to diagnose errors, installation problems, and other issues.
  - Windows Registry Editor enables the correction of embedded software registration information, such as the disk location for a program's files, and Windows Task Manager enables the viewing and management of machine tasks that help you troubleshoot errors and enhance performance.
