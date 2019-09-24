In this lab we used Nessus to run a vulnerability scan against our host-only network, scanning 2-3 targets within.

Lab Directions:

I. Bring up Target 1 and Target 2 servers from the OpenVAS lab on Host-Only Networking
Migrate your Windows 10 VM from "Bridged" to "Host-Only" Networking
Go to Policies - New - Advanced Scan
Name your scan 
Click on Discovery: 
Host Discovery: Uncheck "Test the local host" (this means it won't scan the nessus server itself if it is in scope)
Port Scanning and Service Discovery: Review options
  4. Click on Assessment and review options - default should be OK.
  5. Click on Plugins - Disable all of the "Local Security Checks" plugin families - these only work if you can log into the server
  6. Save the policy
  7. Go to Scans and select the scan you created (at the bottom) as the template
  8. Add your host-only network as the target (e.g. 192.168.160.0/24 ... your subnet might be different)
  9. Name the scan (recommend using target_policy)
10. Launch the scan (should take 5-10 minutes to run)
11. View results - Filter so that only Medium, High, and Critical vulnerabilities show and export a CSV report
12. Submit report.

