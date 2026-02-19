# Meeting Details

Weekly on Tuesday 15:00 Greenwich, London time.
[FD.io Zoom Meeting room (passcode <remove spaces> '4 1 2 3 2 4')](https://zoom.us/my/fastdata?pwd=Z3Z0UnJyUmRIMlU3eTJLcGF6VEptQT09).

If no DST in Europe and US: 07:00 PST, 10:00 EST, 15:00 UTC, 15:00 UK/GMT, 16:00 CET, 17:00 Israel Std Time, 20:30 India Std Time, 23:00 China Std Time.

If DST in Europe: 07:00 PDT, 10:00 EDT, 14:00 UTC, 15:00 UK/BST, 16:00 CEST, 17:00 Israel Summer Time, 19:30 India Std Time, 22:00 China Std Time.

If no DST in Europe and DST in US: 08:00 PDT, 11:00 EDT, 15:00 UTC, 15:00 UK/GMT, 16:00 CET, 17:00 Israel Std Time, 20:30 India Std Time, 23:00 China Std Time.

```
Topic: FD.io CSIT Project Meeting

Join from PC, Mac, Linux, iOS or Android: https://zoom.us/my/fastdata?pwd=Z3Z0UnJyUmRIMlU3eTJLcGF6VEptQT09

Or iPhone one-tap (US Toll):  +14086380968,,5301185804# or +16465588656,,5301185804#

Or Telephone:
    Dial: +1 408 638 0968 (US Toll) or +1 646 558 8656 (US Toll)
    +1 855 880 1246 (US Toll Free)
    +1 877 369 0926 (US Toll Free)
    Meeting ID: 530 118 5804
    International numbers available: https://zoom.us/zoomconference?m=ppBOQMQTVxGYmbxNsVemC6KNo8eX2ptF
```

Issues connecting to the meeting?  Contact: Maciek Konstantynowicz <mkonstan@cisco.com>.

### IRC
* #fdio-meeting room on https://libera.chat/
  * More info: https://lists.fd.io/g/csit-dev/message/4345
  * Web-based IRC client: https://web.libera.chat/

## Agenda

The next CSIT meeting is scheduled for '''Tuesday''' 10-Feb 15:00-16:00 London time / 07:00-08:00 PST. Proposed topics:

1. #startmeeting "FD.io CSIT Project Meeting"
2. #chair dwallacelf Kai98 vrpolak mackonstan tifrank
3. #topic Agenda bashing
4. #topic VPP update
5. #topic TSC update
6. #topic Other LFN Projects updates
7. VPP and CSIT (not so hot) items
   * #topic HW accelerators
     * Wireguardhw [has](https://github.com/FDio/csit/issues/4090) [issues](https://github.com/FDio/csit/issues/4045), they look related to pure VPP code (at least not to drivers alone).
8. #topic New tests
   * #topic k8s cni - calico-vpp
   * #topic sfdp baseline tests
9. [#topic CSIT-2510 release](https://wiki.fd.io/view/CSIT/csit2510_plan)
10. [#topic CSIT-2602 plan](https://wiki.fd.io/view/CSIT/csit2602_plan)
11 #topic Physical Infrastructure
   * [fdio_dc_testbed_specifications](https://csit.fd.io/cdocs/infrastructure/fdio_dc_testbed_specifications/): Intel Xeon ICX/SPR/EMR/GNR, Arm ALT/OCT, Nvidia GRC, Intel SNR/ICXD, AMD Zen2.
   * [Updated LFN FD.io infra support documentation](https://wiki.fd.io/view/Infrastructure_Support).
   * Lab extension points
   * Lab equipment decommissioning
12. #topic Virtual Infrastructure, CI/CD
    * LFN FD.io CI/CD systems.
    * Jenkins -> Github Actions migration
13. #topic Environment, Framework
    * TRex + e810 DPDK compatibility => moving to TRex v3.07 supporting e810.
    * VPP API tracking.
14. #topic Trending and Test Failures
    * [CSIT Test Failures Tracking Wiki](https://wiki.fd.io/view/CSIT/TestFailuresTracking)
    * [CSIT Performance Dashboard](http://csit.fd.io/)
      * [Performance Trending](http://csit.fd.io/trending/)
      * [Per Release Performance](http://csit.fd.io/report/)
      * [Test Job Statistics](http://csit.fd.io/stats/)
      * [Failures and Anomalies](http://csit.fd.io/news/)
15. #topic Analytics, Presentation. 
16. #topic Fd.io Events
    * https://fosdem.org/2026/ 31jan - 1feb 2026
    * [teamup Event calendar and Zoom links](https://teamup.com/ksgw6qzqcmg9zbzsfq)
17. #topic Housekeeping
18. #endmeeting


Current status of rls testing:

[rls2602-2026-02-17.xlsx](https://github.com/user-attachments/files/25411830/rls2602-2026-02-17.xlsx)


