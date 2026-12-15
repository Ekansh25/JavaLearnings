- topics https://engineering-atlas.in/system-design/core-concepts/performance-vs-scalability/
- Simialary Github - https://github.com/abhishekgoyal17/one-stop-system-design-resource

- Animated flow - https://designedtoscale.app

- Start from there - https://youtube.com/playlist?list=PLPOrzEadD7Ew&si=A0jX0SmFayt9Kypo
- playlist 
    - https://youtube.com/playlist?list=PLinedj3B30sBlBWRox2V2tg9QJ2zr4M3o&si=K0M-O9lyMmoE6YHP
    - https://youtube.com/playlist?list=PLdNCznBZ77NriBGbbHTdM34cvx7dLKi-_&si=FmHp5wBEN0dHLG1-
- Interview Prep 
    - https://youtu.be/oz5c88cO5P8?si=DESXlHkrDSWYhlgR
    - https://youtube.com/playlist?list=PLdNCznBZ77NqqZMrLPRb1RLm7LObOCb21&si=vJCdkMIdel2KYIIy

- Let's Handle 1 million requests per second - https://youtu.be/W4EwfEU8CGA?si=RtJmOXPIj5sQ2qO1

![Image Description](/SystemDesign/Public/1.png)
![Image Description](/SystemDesign/Public/2.png)
![Image Description](/SystemDesign/Public/3.png)
![Image Description](/SystemDesign/Public/4.png)
![Image Description](/SystemDesign/Public/5.png)
![Image Description](/SystemDesign/Public/6.png)
![Image Description](/SystemDesign/Public/7.png)
![Image Description](/SystemDesign/Public/8.png)
![Image Description](/SystemDesign/Public/9.png)
![Image Description](/SystemDesign/Public/10.png)
![Image Description](/SystemDesign/Public/11.png)
![Image Description](/SystemDesign/Public/12.png)
![Image Description](/SystemDesign/Public/13.png)
![Image Description](/SystemDesign/Public/14.png)
![Image Description](/SystemDesign/Public/15.png)
![Image Description](/SystemDesign/Public/16.png)
![Image Description](/SystemDesign/Public/17.png)
![Image Description](/SystemDesign/Public/18.png)
![Image Description](/SystemDesign/Public/19.png)
![Image Description](/SystemDesign/Public/20.png)
![Image Description](/SystemDesign/Public/21.png)
![Image Description](/SystemDesign/Public/22.png)
![Image Description](/SystemDesign/Public/23.png)
![Image Description](/SystemDesign/Public/24.png)
![Image Description](/SystemDesign/Public/25.png)
![Image Description](/SystemDesign/Public/26.png)
![Image Description](/SystemDesign/Public/27.png)
![Image Description](/SystemDesign/Public/28.png)
![Image Description](/SystemDesign/Public/29.png)
![Image Description](/SystemDesign/Public/30.png)
![Image Description](/SystemDesign/Public/31.png)
![Image Description](/SystemDesign/Public/32.png)
![Image Description](/SystemDesign/Public/33.png)
![Image Description](/SystemDesign/Public/34.png)
![Image Description](/SystemDesign/Public/35.png)
![Image Description](/SystemDesign/Public/36.png)
![Image Description](/SystemDesign/Public/37.png)
![Image Description](/SystemDesign/Public/38.png)
![Image Description](/SystemDesign/Public/39.png)
![Image Description](/SystemDesign/Public/40.png)
![Image Description](/SystemDesign/Public/41.png)

- So Rule 1. Scale Vertically first becz rule is simple, then scale horizontally when you **hit the limit** or when you can't afford **Single Point of Failure**.

![Image Description](/SystemDesign/Public/42.png)

![Image Description](/SystemDesign/Public/43.png)
![Image Description](/SystemDesign/Public/44.png)
![Image Description](/SystemDesign/Public/45.png)
![Image Description](/SystemDesign/Public/46.png)
![Image Description](/SystemDesign/Public/47.png)
![Image Description](/SystemDesign/Public/48.png)
![Image Description](/SystemDesign/Public/49.png)
![Image Description](/SystemDesign/Public/50.png)
![Image Description](/SystemDesign/Public/51.png)
![Image Description](/SystemDesign/Public/52.png)
![Image Description](/SystemDesign/Public/53.png)
![Image Description](/SystemDesign/Public/54.png)
![Image Description](/SystemDesign/Public/55.png)
![Image Description](/SystemDesign/Public/56.png)
![Image Description](/SystemDesign/Public/57.png)
![Image Description](/SystemDesign/Public/58.png)
![Image Description](/SystemDesign/Public/59.png)
![Image Description](/SystemDesign/Public/60.png)
![Image Description](/SystemDesign/Public/61.png)
![Image Description](/SystemDesign/Public/62.png)

- But as we see there is one thing wrong that is DNS only point to just one server, but we have multiple servers so which of the server will recieve the request

![Image Description](/SystemDesign/Public/63.png)
![Image Description](/SystemDesign/Public/64.png)
![Image Description](/SystemDesign/Public/65.png)
![Image Description](/SystemDesign/Public/66.png)
![Image Description](/SystemDesign/Public/67.png)
![Image Description](/SystemDesign/Public/68.png)
![Image Description](/SystemDesign/Public/69.png)
![Image Description](/SystemDesign/Public/70.png)
![Image Description](/SystemDesign/Public/71.png)
![Image Description](/SystemDesign/Public/72.png)
![Image Description](/SystemDesign/Public/73.png)
![Image Description](/SystemDesign/Public/74.png)
![Image Description](/SystemDesign/Public/75.png)
![Image Description](/SystemDesign/Public/76.png)
![Image Description](/SystemDesign/Public/77.png)
![Image Description](/SystemDesign/Public/78.png)
![Image Description](/SystemDesign/Public/79.png)

- when user first request goes to **Server-1** login and session created in **Server-1 Memory** and then the 2nd request to goes to **Server-5 Memory** and it's says user not found and asked for login. This is the biggest thing which breaks when goes from one to Many Server.

![Image Description](/SystemDesign/Public/80.png)

- Because each server maintaining the login session we say, that's why we say these servers are statefull.

![Image Description](/SystemDesign/Public/81.png)
![Image Description](/SystemDesign/Public/82.png)
![Image Description](/SystemDesign/Public/83.png)
![Image Description](/SystemDesign/Public/84.png)

- Always send requests of **User-1** to **Server-1**

![Image Description](/SystemDesign/Public/85.png)

- If any server vanished would any user lose somethings? -> If yes that make the server stateful, and that data doesn't make any sense keeping on server move it to shared storage

![Image Description](/SystemDesign/Public/86.png)
![Image Description](/SystemDesign/Public/87.png)
![Image Description](/SystemDesign/Public/88.png)

- First rule of scaling is making server stateless, now you can kill one, restart one and add one server.

![Image Description](/SystemDesign/Public/89.png)

### Enterview Byte

- You scaled you server from 2 -> 5 and user getting randomly  logged out what could happed?

![Image Description](/SystemDesign/Public/90.png)
![Image Description](/SystemDesign/Public/91.png)
![Image Description](/SystemDesign/Public/92.png)
![Image Description](/SystemDesign/Public/93.png)


- As bonous point you can also mention the `Sticky Session` concept which but now the load won't distribute properly.

![Image Description](/SystemDesign/Public/94.png)
![Image Description](/SystemDesign/Public/95.png)
![Image Description](/SystemDesign/Public/96.png)

- Which database should i use?

![Image Description](/SystemDesign/Public/97.png)
![Image Description](/SystemDesign/Public/98.png)
![Image Description](/SystemDesign/Public/99.png)

- The data model is not the database choice.
- Data Model just says what we stores and how the pieces connect together.

![Image Description](/SystemDesign/Public/100.png)

- you have analyse the access patter based on the question you ask for the users

![Image Description](/SystemDesign/Public/101.png)
![Image Description](/SystemDesign/Public/102.png)
![Image Description](/SystemDesign/Public/103.png)
![Image Description](/SystemDesign/Public/104.png)
![Image Description](/SystemDesign/Public/105.png)
![Image Description](/SystemDesign/Public/106.png)
![Image Description](/SystemDesign/Public/107.png)
![Image Description](/SystemDesign/Public/108.png)
![Image Description](/SystemDesign/Public/109.png)
![Image Description](/SystemDesign/Public/110.png)
![Image Description](/SystemDesign/Public/111.png)
![Image Description](/SystemDesign/Public/112.png)
![Image Description](/SystemDesign/Public/113.png)
![Image Description](/SystemDesign/Public/114.png)
![Image Description](/SystemDesign/Public/115.png)
![Image Description](/SystemDesign/Public/116.png)

### Enterview Byte

