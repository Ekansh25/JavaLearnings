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

![Image Description](/SystemDesign/Public/117.png)
![Image Description](/SystemDesign/Public/118.png)
![Image Description](/SystemDesign/Public/119.png)
![Image Description](/SystemDesign/Public/120.png)
![Image Description](/SystemDesign/Public/121.png)
![Image Description](/SystemDesign/Public/122.png)
![Image Description](/SystemDesign/Public/123.png)
![Image Description](/SystemDesign/Public/124.png)
![Image Description](/SystemDesign/Public/125.png)

- When new user came, then index has to know where to find new user, means every new write to the table means extra work need to do to update the index

![Image Description](/SystemDesign/Public/126.png)
![Image Description](/SystemDesign/Public/127.png)
![Image Description](/SystemDesign/Public/128.png)
![Image Description](/SystemDesign/Public/129.png)
![Image Description](/SystemDesign/Public/130.png)
![Image Description](/SystemDesign/Public/131.png)
![Image Description](/SystemDesign/Public/132.png)
![Image Description](/SystemDesign/Public/133.png)
![Image Description](/SystemDesign/Public/134.png)
![Image Description](/SystemDesign/Public/135.png)
![Image Description](/SystemDesign/Public/136.png)
![Image Description](/SystemDesign/Public/137.png)
![Image Description](/SystemDesign/Public/138.png)
![Image Description](/SystemDesign/Public/139.png)
![Image Description](/SystemDesign/Public/140.png)
![Image Description](/SystemDesign/Public/141.png)
![Image Description](/SystemDesign/Public/142.png)
![Image Description](/SystemDesign/Public/143.png)
![Image Description](/SystemDesign/Public/144.png)
![Image Description](/SystemDesign/Public/145.png)
![Image Description](/SystemDesign/Public/146.png)
![Image Description](/SystemDesign/Public/147.png)
![Image Description](/SystemDesign/Public/148.png)

- How do you keep the cache consistent

![Image Description](/SystemDesign/Public/149.png)
![Image Description](/SystemDesign/Public/150.png)
![Image Description](/SystemDesign/Public/151.png)
![Image Description](/SystemDesign/Public/152.png)
![Image Description](/SystemDesign/Public/153.png)
![Image Description](/SystemDesign/Public/154.png)
![Image Description](/SystemDesign/Public/155.png)
![Image Description](/SystemDesign/Public/156.png)
![Image Description](/SystemDesign/Public/157.png)
![Image Description](/SystemDesign/Public/158.png)
![Image Description](/SystemDesign/Public/159.png)
![Image Description](/SystemDesign/Public/160.png)
![Image Description](/SystemDesign/Public/161.png)
![Image Description](/SystemDesign/Public/162.png)
![Image Description](/SystemDesign/Public/163.png)
![Image Description](/SystemDesign/Public/164.png)
![Image Description](/SystemDesign/Public/165.png)
![Image Description](/SystemDesign/Public/166.png)
![Image Description](/SystemDesign/Public/167.png)
![Image Description](/SystemDesign/Public/168.png)
![Image Description](/SystemDesign/Public/169.png)
![Image Description](/SystemDesign/Public/170.png)
![Image Description](/SystemDesign/Public/171.png)
![Image Description](/SystemDesign/Public/172.png)
![Image Description](/SystemDesign/Public/173.png)
![Image Description](/SystemDesign/Public/174.png)
![Image Description](/SystemDesign/Public/175.png)
![Image Description](/SystemDesign/Public/176.png)
![Image Description](/SystemDesign/Public/177.png)
![Image Description](/SystemDesign/Public/178.png)
![Image Description](/SystemDesign/Public/179.png)
![Image Description](/SystemDesign/Public/180.png)

- Always perform write operation on primary database, becz we perform write on multiple database then there is possiblity of inconsistency of data.

![Image Description](/SystemDesign/Public/181.png)
![Image Description](/SystemDesign/Public/182.png)
![Image Description](/SystemDesign/Public/183.png)
![Image Description](/SystemDesign/Public/184.png)
![Image Description](/SystemDesign/Public/185.png)

- Alan uploads a new photos and that writes to the primary database, and then alan refresh page to view the uploaded photo and that query goes to another replica database, and that does not recieve the phot from primary database yet. 

![Image Description](/SystemDesign/Public/186.png)

- when Alan loads his profiles that query goes to primary database and when other users view Alan profile that query may goes to replica database. that's called **Strong Consistency**.

![Image Description](/SystemDesign/Public/187.png)
![Image Description](/SystemDesign/Public/188.png)
![Image Description](/SystemDesign/Public/189.png)
![Image Description](/SystemDesign/Public/190.png)
![Image Description](/SystemDesign/Public/191.png)
![Image Description](/SystemDesign/Public/192.png)
![Image Description](/SystemDesign/Public/193.png)
![Image Description](/SystemDesign/Public/194.png)
![Image Description](/SystemDesign/Public/195.png)
![Image Description](/SystemDesign/Public/196.png)
![Image Description](/SystemDesign/Public/197.png)
![Image Description](/SystemDesign/Public/198.png)
![Image Description](/SystemDesign/Public/199.png)

- A good shard key divides data properly 

![Image Description](/SystemDesign/Public/200.png)
![Image Description](/SystemDesign/Public/201.png)
![Image Description](/SystemDesign/Public/202.png)
![Image Description](/SystemDesign/Public/203.png)

- Consistent hashing make sure that we will move least amount of data between shards when we add more shards 

![Image Description](/SystemDesign/Public/204.png)
![Image Description](/SystemDesign/Public/205.png)
![Image Description](/SystemDesign/Public/206.png)
![Image Description](/SystemDesign/Public/207.png)