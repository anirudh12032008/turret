# Turret  — Journal Export

- Exported at: 2026-11-28T17:57:51Z
- Project ID: 2602
- Entries: 6

## Entry 1
- ID: 5989
- Author: Anirudh
- Created At: 2025-12-09T02:49:00Z

### Content

So I started working on the design and started to think for ideas of what exactly to use to make the shooting turret. Initially, I thought to use two DC motors to create like two rolling tires and just put the object and we could throw it away. That was a good idea but we had some space constraints as we need to make it a bit easy and a bit clean and use as less as possible motors and the gear system would also be hard to actually arrange. But yeah that was it so then I moved with the rubber band design and the spring designs. So both of them were kind of good designs but we needed to think of what exactly to use. Like I started to research online I found AceBot QD005 kit. They were using one DC motor only to create the whole mechanism and I saw a spring also. So I thought it was a good mechanism to start. I couldn't find any data sheet or existing project related to this turret. So I had to start from scratch. I created the prototype design on my notebook and then I started to 3D design the gear system. I decided to use half gear system. So I created the half gear and a rectangular gear which would be moved by the DC motor. I am using a DC motor with RPM of 200 so it has a really great torque. Initially I printed the mechanism on the bamboo H2D and tested out how it's working and the alignments were pretty good so I didn't have to change anything. Then after the printed part I attached a spring from a normal pen and to insert the spring I used a soldering iron and then heated the spring and melted it into the 3D printed part. Then I tested it out and it worked pretty well. Here is a video also of it working. So the main issue that I was facing that the teeths were nine teeths. So the distance it was going backward due to the motor completing one revolution was around 35 mm while our spring was only of 15 mm, the elongated spring. So there was no way that we could compress it that much and even if we use a bigger spring it would have been a problem. Then I started to explore the rubber band option as we had a lot of rubber bands and rubber band might be the key to actually create a good one because we could easily replace the rubber band and the assembly would also be very very easy. So I switched to the rubber band approach and then I started to work on the design which we will be using. I had to take some measurements for the balls that we are using. So that came out to be around 10 by 10. So I had the 18 by 18 design for the barrel itself because the FDM would take 3 mm each side so it would be around 12 mm only. Then I wanted to like then I spent a lot of time brainstorming on which exactly to use like where should be the placement of these rubber bands and how should we use one rubber band. But till now I have created the mechanism with the rubber band and have two slots and now I will be working on the barrel part and hopefully we will finish it very soon.
![WhatsApp Image 2025-12-09 at 08.12.05_0b879462](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MjE0ODAsInB1ciI6ImJsb2JfaWQifX0=--155ca0b67b2ee8aa6f9c589ed620273fa633853f/WhatsApp%20Image%202025-12-09%20at%2008.12.05_0b879462.jpg)
![WhatsApp Image 2025-12-08 at 15.05.39_0a6a6b0b](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MjE0ODQsInB1ciI6ImJsb2JfaWQifX0=--aac7aef79a457f17f9c0ec054a65cdc67cba7aa4/WhatsApp%20Image%202025-12-08%20at%2015.05.39_0a6a6b0b.jpg)

![image](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MjE0NzUsInB1ciI6ImJsb2JfaWQifX0=--3451569489f1c1fcd4060550bce4ba4c3b76bfde/image.png)![image](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MjE0NzQsInB1ciI6ImJsb2JfaWQifX0=--13f5340ec98197425c3a0000d66d1b67a419fe2f/image.png)
![image](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MjE0NzgsInB1ciI6ImJsb2JfaWQifX0=--5123e85669f8210d8230a3b7281e2be29f970185/image.png)
[WhatsApp Video 2025-12-09 at 08.11.38_dded2afd](/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MjE0ODIsInB1ciI6ImJsb2JfaWQifX0=--8448fef40282e5c660c2b423874dab9f2cd99756/WhatsApp%20Video%202025-12-09%20at%2008.11.38_dded2afd.mp4)
[WhatsApp Video 2025-12-09 at 08.11.48_f593b145](/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MjE0ODMsInB1ciI6ImJsb2JfaWQifX0=--c191da185ec0956f4f9a4cb12b8d66d8462ce362/WhatsApp%20Video%202025-12-09%20at%2008.11.48_f593b145.mp4)

## Entry 2
- ID: 5990
- Author: Anirudh
- Created At: 2026-05-01T05:35:00Z

### Content

Since the last spring method worked decent well, and I thought it could actually work, so I created a CAD consisting of that same mechanism and loaded it into Fusion and created the full CAD involving one DC motor and head on to the H2D to print everything up. And the print came clear and the tolerances were right. Now my next part would be to work on its assembly and code part. This took a while because I was very unsure about how exactly should it look and how the mechanism should exactly work. But after some hit and try, I guess I hit the right point. I also wanted to make sure that it's actually 3D printable and not just some floating stuff. So that part took a while.
![image](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTM1NzMwLCJwdXIiOiJibG9iX2lkIn19--738a71f24c0fbead0f18d699ceb0b72aa2840422/image.png)
![image](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTM1NzMxLCJwdXIiOiJibG9iX2lkIn19--d1f1682fc99d6643f3c1db10c6930549c99da538/image.png)
![image](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTM1NzMyLCJwdXIiOiJibG9iX2lkIn19--e0ad3b7ee18661c084db9ddcb6b2256ad66bd3b1/image.png)

![image](https://blueprint.hackclub.com/user-attachments/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTM1NzMzLCJwdXIiOiJibG9iX2lkIn19--1c3c9355de2a75a1de1eb1a196b53ac8263e05dd/image.png)

## Entry 3
- ID: 5991
- Author: Anirudh
- Created At: 2026-05-08T03:31:26Z

### Content

Project transferred from Blueprint!

## Entry 4
- ID: 17152
- Author: Anirudh
- Created At: 2026-08-11T10:09:36Z

### Content

# Finished the top and main part 

till now there were like soooo many different messed up stuff in the model design I had to redesign the model completely from scratch and assemble it
![Screenshot 2026-08-11 at 3.23.13 PM.png](/user-attachments/blobs/redirect/eyJfcmFpbHMiOnsiZGF0YSI6NDMxODgsInB1ciI6ImJsb2JfaWQifX0=--71d326e22d53cdae7c16f7c1261ea38e130545f8/Screenshot 2026-08-11 at 3.23.13 PM.png)


i started with making the main functionality and a fly wheel mechanism to deal with the functionality then I started to desgin how the circuits should work though after alot of thinking I do belive i am gonna change it to account only for movement via a external control instead of MCU due to limited time and components 




the main issue that I was facing is the limited tolerances and how effecting will the fly wheel work since it was the main part without it the nerf darts would not shoot well, good thing i already have a 3d printed with the help of which I was able to print all the parts properly, i had to do a reprint of a few parts but after all it was worth it.

i had to find all the components used from my components bin since it was pretty hard to find all of them but yea finally it worked and I am very very happy.

i tested the range of it and its around 15ft which is honestly very good for this
this was with 5v power supply and with better motors and 12V it could spike up ever more but I would like to keep it around this only 




once the main shooting mechanism was done I started to work on the rotational axis, i tried my best to accomadate y axis rotation but I failed so I fall back to x axis rotation with the help of a n-20 motor which made it very accurate and actually working!!!
to simplify the project i would be using a external button to control both the flywheel and the n20 motor for rotation since mcu would just work with the motor driver but I am eliminating it, it could always be here in future but right now i can't due to limit time and uni starting very soon!!



i finalized the gear mechanism and printed the new iteration but i did face a few issues with it due to its leg not working properly and power not enough for the flywheel but after a few more adjustments eeverything was kinda good, the legs are still a issue and so is the base but I will fix that in my next iteration other then that everything seems finalized and amazing and I just want to finish it ASAP

### Recording Links

- https://public.lapse-hackclub.link/timelapses/C0zJxF0EvC0p/timelapse-C0zJxF0EvC0p.mp4
- https://public.lapse-hackclub.link/timelapses/56UTbMuYxH_E/timelapse-56UTbMuYxH_E.mp4
- https://public.lapse-hackclub.link/timelapses/F4HBENDfFCYX/timelapse-F4HBENDfFCYX.mp4
- https://public.lapse-hackclub.link/timelapses/RDdi2c_jByJt/timelapse-RDdi2c_jByJt.mp4
- https://public.lapse-hackclub.link/timelapses/XlNvH7YH8g20/timelapse-XlNvH7YH8g20.mp4
- https://public.lapse-hackclub.link/timelapses/aTlC-_o6Sgla/timelapse-aTlC-_o6Sgla.mp4
- https://public.lapse-hackclub.link/timelapses/p4CNTcjLnvWc/timelapse-p4CNTcjLnvWc.mp4
- https://lookout.hackclub.com/api/media/eb9f2588-b54b-4fe0-8bb7-6c8472cea9ab/video.mp4
- https://lookout.hackclub.com/api/media/85e20ca4-3cd9-4c64-af5f-94d50bddafc4/video.mp4
- https://lookout.hackclub.com/api/media/496b1d6b-eb59-4c84-bd20-40140e35b908/video.mp4
- https://lookout.hackclub.com/api/media/0ed7a34b-2ebb-4e3a-b285-16acb1236eb9/video.mp4
- https://lookout.hackclub.com/api/media/5a67a596-892b-4feb-837d-07933180e2bc/video.mp4
- https://lookout.hackclub.com/api/media/cc6add81-b815-47ba-a420-c1a00532487c/video.mp4
- https://lookout.hackclub.com/api/media/1cb75ed5-8fae-473e-9f0f-1fd542769ae0/video.mp4
- https://lookout.hackclub.com/api/media/d69f4796-4b37-40d6-b01f-66d7d87eda4d/video.mp4
- https://lookout.hackclub.com/api/media/cf39c212-01af-40bd-a546-56ccdb564c79/video.mp4

## Entry 5
- ID: 17153
- Author: Anirudh
- Created At: 2026-08-11T10:14:24Z

### Content

# fixed the base and legs
since the old model base and legs were pretty bad so I tried my best to fix it by changing the base completely and changing the design for the legs, i gave the print and lets just hope it turns out to be good!
![Screenshot 2026-08-11 at 3.43.11 PM.png](/user-attachments/blobs/redirect/eyJfcmFpbHMiOnsiZGF0YSI6NDMxOTEsInB1ciI6ImJsb2JfaWQifX0=--60dfa316b08751d5817538f3123712a520da4dfc/Screenshot 2026-08-11 at 3.43.11 PM.png)


### Recording Links

- https://lookout.hackclub.com/api/media/63d026d8-3fae-4b4c-9f02-17246e1c334f/video.mp4

## Entry 6
- ID: 17318
- Author: Anirudh
- Created At: 2026-08-19T03:07:03Z

### Content

finally finished my full project completed the remaining base, kinda broke and fixed the n20 motor, worked on the firmware and circuit ( lapse messed up so time is lost sobbb ) 
organized the full repo, created bom and zine and ready to submit at deadline lol

![Screenshot 2026-08-19 at 8.20.45 AM.png](/user-attachments/blobs/redirect/eyJfcmFpbHMiOnsiZGF0YSI6NDM3MjksInB1ciI6ImJsb2JfaWQifX0=--f2f2e5599fb0d8867c01339ec1b10ce86d672d29/Screenshot 2026-08-19 at 8.20.45 AM.png)


### Recording Links

- https://lookout.hackclub.com/api/media/c31501de-03c5-4272-8da8-10274aea6f8f/video.mp4
- https://lookout.hackclub.com/api/media/84169300-5c6e-42e5-bdfe-18dbfde9cced/video.mp4
- https://lookout.hackclub.com/api/media/8e548fa9-fa7a-4418-9848-d38bfdb88b97/video.mp4
