# CSIT meeting

**The next CSIT meeting is scheduled for Tuesday 24-Nov 2026 15:00-16:00 London time / 07:00-08:00 Pacific Time.**

Weekly on Tuesday 15:00 Greenwich, London time.
[FD.io Zoom Meeting room (passcode <remove spaces> '4 1 2 3 2 4')](https://zoom.us/my/fastdata?pwd=Z3Z0UnJyUmRIMlU3eTJLcGF6VEptQT09).

If no DST in Europe and US: 07:00 PST, 10:00 EST, 15:00 UTC, 15:00 UK/GMT, 16:00 CET, 17:00 Israel Std Time, 20:30 India Std Time, 23:00 China Std Time.

If DST in Europe: 07:00 PDT, 10:00 EDT, 14:00 UTC, 15:00 UK/BST, 16:00 CEST, 17:00 Israel Summer Time, 19:30 India Std Time, 22:00 China Std Time.

If no DST in Europe and DST in US: 08:00 PDT, 11:00 EDT, 15:00 UTC, 15:00 UK/GMT, 16:00 CET, 17:00 Israel Std Time, 20:30 India Std Time, 23:00 China Std Time.

## How to join

Join from PC, Mac, Linux, iOS or Android: https://zoom.us/my/fastdata?pwd=Z3Z0UnJyUmRIMlU3eTJLcGF6VEptQT09

Or iPhone one-tap (US Toll):  +14086380968,,5301185804# or +16465588656,,5301185804#

Or Telephone:
    Dial: +1 408 638 0968 (US Toll) or +1 646 558 8656 (US Toll)
    +1 855 880 1246 (US Toll Free)
    +1 877 369 0926 (US Toll Free)
    Meeting ID: 530 118 5804
    International numbers available: https://zoom.us/zoomconference?m=ppBOQMQTVxGYmbxNsVemC6KNo8eX2ptF

Issues connecting to the meeting?  Contact: Maciek Konstantynowicz <mkonstan@cisco.com>.

## IRC
* #fdio-meeting room on https://libera.chat/
  * More info: https://lists.fd.io/g/csit-dev/message/4345
  * Web-based IRC client: https://web.libera.chat/gamja

## Agenda

Proposed topics:

1. #startmeeting "FD.io CSIT Project Meeting"
2. #chair dwallacelf Kai98 vrpolak mackonstan tifrank
3. #topic Agenda bashing
4. #topic VPP update
5. #topic TSC update
6. #topic Other LFN Projects updates
7. Selected VPP and CSIT items:
    * RDMA-core CX5 regression on 2n-zn2 will probably need a VPP API change in 2702 cycle.
    * Ipsec swasync got [broken](https://csit.fd.io/trending/#eNrtmM1qhDAQgJ_GXsqIGrN66aFb36Nk43QN-BOSbFf79FVbiBYKshVcSy4qmZgZ5-ODQW0aha8ayyePHr3k6EWJyPuLR54f-9u7lEBqELyFMAjOGMmQt4e8hapsKXDVSdNASMP0BBEHNIWQsZAaeWrqUl-Z7moOmheYX0pU0EdPTCOI2gBDHdHDmVdQKTVkjF6GjPnFzNLbiCw6G_m1KLufKWT2ha9abdSgniS6rXJ72ptiFWrxgfbIsSt2B-_7bIMRn1diOjmJzhpSNLZQOvAJA58EPg39ZPKxdjEdFmnmJdkY2gapzB3SGdJZQzZESpyly5GSXVhKnKVrIb0XS2Nn6XKk8S4sjZ2layHd3lJRidYNvD-IDk3Z67z7R6D_U9Hbgd6JoW7YXQ6U7MFQN-quBfRODHWD7nKg8R4MdWPuWkDXMpRmD3WjqvH_bv-si-YKRglW6u-lT3rhQvQ) on 3n-icx late September.
    * 3n-gnr [anomalies](https://csit.fd.io/comparisons/#eNqNkNEKgjAUhp_GbsLYFmY3XaTeBiG9gMxjSG6usynURc_eptYyCIKx7T__dziHX0MD3EC5C-IkYDFCBQiSg_0H6_1yrGowkz5hZ610ORRdZ93KGVp2L9Q-vVJOjLx1ekBvYqPZhpKQbVb2Rk4fxMO1rLDw7FqGZ4khJeQMTFHYUsKvYanKi2_hLb63jtwqNHUyyia_QqHr-xcS0W0yo4y5qTlzzHI_5JDnEx4P5zVaqAL_yMxShQDzGYOPZUT6oungd0psTGmYvpAtip3bMsoWbWeaGlBP-gnTrnsv) probably explained by native crypto not used on generic.
    * It seems csit-4045 (WireduardHW crashing more frequently since recent VPP edits) got fixed before rls2610, will confirm in RCA.
    * New issues in master trending, details and tickets after RCA.
8. #topic New tests
    * SFDP NAT in 2610.
9. #topic [CSIT-2610 plan](https://github.com/FDio/csit/wiki/CSIT-Release-Plan#csit-rls2610)
10. #topic Physical Infrastructure
   * [fdio_dc_testbed_specifications](https://csit.fd.io/cdocs/infrastructure/fdio_dc_testbed_specifications/): Intel Xeon ICX/SPR/EMR/GNR, Arm ALT/OCT, Nvidia GRC, AMD Zen2.
   * [Updated LFN FD.io infra support documentation](https://wiki.fd.io/view/Infrastructure_Support).
   * Lab extension points
   * Lab equipment decommissioning
11. #topic Virtual Infrastructure, CI/CD
    * LFN FD.io CI/CD systems.
12. #topic Environment, Framework
    * TRex + e810 DPDK compatibility => moving to TRex v3.07 supporting e810.
    * VPP API tracking.
13. #topic Trending and Test Failures
    * [CSIT Test Failures Tracking Wiki](https://wiki.fd.io/view/CSIT/TestFailuresTracking)
    * [CSIT Performance Dashboard](http://csit.fd.io/)
      * [Performance Trending](http://csit.fd.io/trending/)
      * [Per Release Performance](http://csit.fd.io/report/)
      * [Test Job Statistics](http://csit.fd.io/stats/)
      * [Failures and Anomalies](http://csit.fd.io/news/)
14. #topic Analytics, Presentation. 
15. #topic Fd.io Events
16. #topic Housekeeping
    * Current backup of https://github.com/FDio/csit/wiki is apparently in https://lf-networking.atlassian.net/wiki/spaces/FDio/pages/909475855/CSIT
    * Maciek, Tibor - will work (load-share) to verify ALL of https://github.com/FDio/csit/wiki is backed up in [fd.io](https://fd.io/) confluence. and we will also is back it up in another place for archiving. will notify community once this is accomplished and confirmed all-clear.
17. #endmeeting

## Meeting Minutes

Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)

### 2026-11-17

| [Minutes](http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-11-17-14.57.html) | [Minutes (text)](http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-11-17-14.57.txt) | [Log](http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-11-17-14.57.log.html) |
|---|---|---|

### 2026-11-10

* Meeting ended Tue Nov 10 15:28:43 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-11-10-15.02.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-11-10-15.02.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-11-10-15.02.log.html

### 2026-11-03

| [Minutes](http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-11-03-14.51.html) | [Minutes (text)](http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-11-03-14.51.txt) | [Log](http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-11-03-14.51.log.html) |
|---|---|---|

### 2026-10-27

* Meeting ended Tue Oct 27 15:11:14 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-10-27-15.00.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-10-27-15.00.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-10-27-15.00.log.html

### 2026-10-20

* Meeting ended Tue Oct 20 14:24:19 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-10-20-13.50.txt
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-10-20-13.50.html
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-10-20-13.50.log.html

### 2026-10-13

* Meeting ended Tue Oct 13 14:23:28 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-10-13-14.01.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-10-13-14.01.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-10-13-14.01.log.html

### 2026-10-06

* Meeting ended Tue Oct  6 14:23:28 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-10-06-14.02.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-10-06-14.02.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-10-06-14.02.log.html

### 2026-09-29

* Meeting ended Tue Sep 29 14:24:05 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-09-29-13.56.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-09-29-13.56.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-09-29-13.56.log.html

### 2026-09-22

* Meeting ended Tue Sep 22 14:14:52 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-09-22-13.59.log.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-09-22-13.59.txt
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-09-22-13.59.html

### 2026-09-15

* Meeting ended Tue Sep 15 14:16:34 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-09-15-14.02.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-09-15-14.02.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-09-15-14.02.log.html

### 2026-09-08

* Meeting ended Tue Sep  8 14:18:34 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-09-08-14.02.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-09-08-14.02.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-09-08-14.02.log.html

### 2026-09-01

* Meeting ended Tue Aug 25 14:32:02 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-09-01-14.00.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-09-01-14.00.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-09-01-14.00.log.html

### 2026-08-25

* Meeting ended Tue Aug 25 14:32:02 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-08-25-13.59.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-08-25-13.59.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-08-25-13.59.log.html

### 2026-08-18

* Meeting ended Tue Aug 18 14:19:36 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-08-18-13.59.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-08-18-13.59.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-08-18-13.59.log.html

### 2026-08-11

* Meeting ended Tue Aug 11 14:33:48 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-08-11-13.59.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-08-11-13.59.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-08-11-13.59.log.html

### 2026-08-04

* Meeting ended Tue Jul 28 14:40:57 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-08-04-13.52.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-08-04-13.52.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-08-04-13.52.log.html

### 2026-07-28

* Meeting ended Tue Jul 28 14:40:57 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-07-28-14.02.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-07-28-14.02.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-07-28-14.02.log.html

### 2026-07-21

* Meeting ended Tue Jul 21 14:19:18 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-07-21-13.58.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-07-21-13.58.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-07-21-13.58.log.html

### 2026-07-14

* Meeting ended Tue Jul 14 14:19:18 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-07-14-13.58.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-07-14-13.58.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-07-14-13.58.log.html

### 2026-07-07

* Meeting ended Tue Jul  7 14:20:43 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-07-07-14.00.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-07-07-14.00.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-07-07-14.00.log.html

### 2026-06-30

* Meeting ended Tue Jun 30 14:06:59 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-06-30-13.53.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-06-30-13.53.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-06-30-13.53.log.html

### 2026-06-23

* Meeting ended Tue Jun 23 14:21:49 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-06-23-14.02.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-06-23-14.02.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-06-23-14.02.log.html

### 2026-06-16

* Meeting ended Tue Jun  16 14:38:28 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-06-16-14.02.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-06-16-14.02.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-06-16-14.02.log.html

### 2026-06-09

* Meeting ended Tue Jun  9 14:33:32 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-06-09-14.02.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-06-09-14.02.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-06-09-14.02.log.html

### 2026-06-02

* Meeting ended Tue Jun  2 14:43:44 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-06-02-14.05.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-06-02-14.05.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-06-02-14.05.log.html

### 2026-05-26

* Meeting ended Tue May 26 14:18:09 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-05-26-14.01.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-05-26-14.01.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-05-26-14.01.log.html

### 2026-05-19

* Meeting ended Tue May 19 14:41:11 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-05-19-14.07.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-05-19-14.07.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-05-19-14.07.log.html

### 2026-05-12

* Meeting ended Tue May 12 14:38:27 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-05-12-14.01.html
* Minutes (text): https://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-05-12-14.01.txt
* Log:            https://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-05-12-14.01.log.html

### 2026-04-21

* Meeting ended Tue Apr 21 14:52:49 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-04-21-14.04.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-04-21-14.04.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-04-21-14.04.log.html

### 2026-04-14

* Meeting ended Tue Apr 14 14:40:55 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-04-14-14.01.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-04-14-14.01.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-04-14-14.01.log.html

### 2026-04-07

* Meeting ended Tue Apr  7 14:02:40 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-04-07-13.57.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-04-07-13.57.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-04-07-13.57.log.html

### 2026-03-24

* Meeting ended Tue Mar 24 15:05:09 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-03-24-15.01.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-03-24-15.01.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-03-24-15.01.log.html

### 2026-03-17

* Meeting ended Tue Mar 17 15:25:12 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-03-17-14.52.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-03-17-14.52.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-03-17-14.52.log.html

### 2026-03-03

* Meeting ended Tue Mar  3 15:10:58 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-03-03-14.56.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-03-03-14.56.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-03-03-14.56.log.html

### 2026-02-24

* Meeting ended Tue Feb 24 15:38:23 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-02-24-14.57.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-02-24-14.57.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-02-24-14.57.log.html

### 2026-02-17

* Meeting ended Tue Feb 17 15:33:24 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-02-17-15.01.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-02-17-15.01.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-02-17-15.01.log.html

### 2026-02-10

* Meeting ended Tue Feb 10 15:30:57 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-02-10-15.04.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-02-10-15.04.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-02-10-15.04.log.html

### 2026-02-03

* Meeting ended Tue Feb  3 15:32:18 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-02-03-15.05.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-02-03-15.05.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-02-03-15.05.log.html

### 2026-01-27

* Meeting ended Tue Jan 27 15:20:20 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-01-27-15.00.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-01-27-15.00.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-01-27-15.00.log.html

### 2026-01-20

* Meeting ended Tue Jan 20 15:21:57 2026 UTC. Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-01-20-15.03.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-01-20-15.03.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-01-20-15.03.log.html

### 2026-01-13

* Meeting ended Tue Jan 13 15:26:33 2026 UTC.  Information about MeetBot at http://wiki.debian.org/MeetBot . (v 0.1.4)
* Minutes:        http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-01-13-15.01.html
* Minutes (text): http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-01-13-15.01.txt
* Log:            http://ircbot.wl.linuxfoundation.org/meetings/fdio-meeting/2026/_fd_io_csit_project_meeting_/fdio-meeting-_fd_io_csit_project_meeting_.2026-01-13-15.01.log.html
