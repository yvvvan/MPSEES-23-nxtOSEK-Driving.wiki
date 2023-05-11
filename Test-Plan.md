Test Framework: [Google Test](https://google.github.io/googletest/)

## System Tests:

Test Name | Start Date | End Date | Description
:-- | :-- | :-- | :--
[Safety] Emergency Stop | 22.05. | 19.07. | Motor stops 100ms after Warnsignal
[Safety] Stop at collision | 01.06. | 19.07. | Object detection at least 20cm before
[Safety] Leaving driving area | 01.06. | 19.07. | don't drive over any lanes
[Driving] Create Map | 28.06. | 19.07. | Robot creates the map in which it is placed autonomously
[Driving] Drive Path | 28.06. | 19.07. | The robot can drive autonomously from Point A to Point B on the map controlled via the Web-Interface

   

## Unit Tests:

Test Name | Start Date | End Date | Description
:-- | :-- | :-- | :--
[Backend] Ping between Backend and Controller | 22.05. | 19.07. | send ping
[LEGO Hat Lib] Drive forward | 22.05. | 19.07. | accelerate until maximum speed, keep maximum speed for 5s and decelerate afterwards
[LEGO Hat Lin] Turning | 22.05. | 19.07. | turn 180° left and right