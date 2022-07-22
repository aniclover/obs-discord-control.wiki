Here's how to use this bot in the Discord server.

* Bot Name: obs-hub-control
* Channel: #obs-hub-control

You can only interact with the bot in the designated channel.

Most of the time, you will interact by clicking on the bot's UI, but there are also some slash commands.

## Bot UI
![image](https://user-images.githubusercontent.com/2078819/180348722-8da663ab-4806-41c0-aa37-3b63b78067f6.png)

### Conventions
* Blue buttons affect the preview scene
* Red buttons affect the program scene

### UI Elements
| ![image](https://user-images.githubusercontent.com/2078819/180349487-20d3f238-9185-4214-9c2c-aba7cb1f8d2e.png) | ![image](https://user-images.githubusercontent.com/2078819/180349518-ee6446c6-184c-4a8e-ba2c-61e2cde8f05f.png)| ![image](https://user-images.githubusercontent.com/2078819/180349543-147ac9e1-8137-4992-b246-39faa92b8c17.png)| ![image](https://user-images.githubusercontent.com/2078819/180349572-1804518c-e692-4f62-983d-7c7a19304631.png) |
|----|----|----|----|
| Preview Scene Up | Preview Scene Down | Timetable Manual Retract | Timetable Manual Advance|

|![image](https://user-images.githubusercontent.com/2078819/180349645-00fa5cf5-fea1-4c20-963b-0a7acfe21098.png)|
|----|
| Set dB of media source in preview scene to specified value |

|![image](https://user-images.githubusercontent.com/2078819/180349812-1e5465ac-c5c4-4fc7-9208-c1ad8f94a634.png)|![image](https://user-images.githubusercontent.com/2078819/180349821-d0dd5f81-51a5-41eb-93fd-ee4bf7df28de.png)|![image](https://user-images.githubusercontent.com/2078819/180349847-0985b495-54f1-425c-9008-838ed2725586.png)|![image](https://user-images.githubusercontent.com/2078819/180349882-c7758091-0fbf-43db-8410-91df0b028cff.png)|![image](https://user-images.githubusercontent.com/2078819/180349910-4380b787-b069-4588-8d49-80d033aa580a.png)|
|---|---|---|---|---|
| Play/pause preview media | Reload preview media | Autoscale/center preview media | Lower preview media volume by 0.5 dB | Raise preview media volume by 0.5 dB |

|![image](https://user-images.githubusercontent.com/2078819/180350255-5a411516-4dcc-47ed-a1c8-fcb10a7322e7.png)|
|---|
| Not implemented |

|![image](https://user-images.githubusercontent.com/2078819/180350313-53d7f647-9610-42fa-9c57-f8af90a9f8ad.png)|![image](https://user-images.githubusercontent.com/2078819/180350349-82a930b8-48b5-4ed2-9492-e61e9cc2818d.png)|![image](https://user-images.githubusercontent.com/2078819/180350386-73e2a317-7477-407a-bb6b-e193e618516a.png)|![image](https://user-images.githubusercontent.com/2078819/180350410-a3cdbe4d-72af-4e72-93db-43b6301768c5.png)|![image](https://user-images.githubusercontent.com/2078819/180350431-c957d4bb-144e-4dd1-8604-0bd030ba39f1.png)|
|---|---|---|---|---|
|Play/pause program media (you should never need this)|Reload program media (hope you should never need  this)|Trigger Automated Transition|Lower program media volume by 0.5 db|Raise program media volume by 0.5 dB|

### Automated Transitions ![image](https://user-images.githubusercontent.com/2078819/180350386-73e2a317-7477-407a-bb6b-e193e618516a.png)
This is what you're here for.
1. All sources other than the current playing source in the program scene and Master should be muted and at 100% volume
1. Set the preview dB to the desired target volume (usually at a level where it **peaks at -20 dB** on AniCLover's setup)
1. `Transition Target Volume` will be automatically updated to be the preview dB
1. Click ![image](https://user-images.githubusercontent.com/2078819/180350386-73e2a317-7477-407a-bb6b-e193e618516a.png)
1. Audio will begin crossfading between the program and preview scene right away*
1. After a delay of `Transition Visual Delay`, OBS scene transition will start and timetable advance will be triggered. If the preview media is local (e.g. a recording), it will begin playing when the OBS transition is triggered.

[*] "Crossfade" means the preview volume will go to 0%, unmute, and then gradually increase to `Transition Target Volume` while the program volume simultaneously goes to 0% over a duration of `Transition Crossfade`. After this is complete, the new preview source will be muted and brought back to 100% volume.




