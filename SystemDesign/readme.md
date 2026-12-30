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

![Image Description](/SystemDesign/Public/208.png)
![Image Description](/SystemDesign/Public/209.png)
![Image Description](/SystemDesign/Public/210.png)
![Image Description](/SystemDesign/Public/211.png)
![Image Description](/SystemDesign/Public/212.png)
![Image Description](/SystemDesign/Public/213.png)
![Image Description](/SystemDesign/Public/214.png)
![Image Description](/SystemDesign/Public/215.png)
![Image Description](/SystemDesign/Public/216.png)
![Image Description](/SystemDesign/Public/217.png)
![Image Description](/SystemDesign/Public/218.png)
![Image Description](/SystemDesign/Public/219.png)
![Image Description](/SystemDesign/Public/220.png)
![Image Description](/SystemDesign/Public/221.png)
![Image Description](/SystemDesign/Public/222.png)
![Image Description](/SystemDesign/Public/223.png)
![Image Description](/SystemDesign/Public/224.png)
![Image Description](/SystemDesign/Public/225.png)
![Image Description](/SystemDesign/Public/226.png)
![Image Description](/SystemDesign/Public/227.png)
![Image Description](/SystemDesign/Public/228.png)
![Image Description](/SystemDesign/Public/229.png)
![Image Description](/SystemDesign/Public/230.png)
![Image Description](/SystemDesign/Public/231.png)
![Image Description](/SystemDesign/Public/232.png)
![Image Description](/SystemDesign/Public/233.png)
![Image Description](/SystemDesign/Public/234.png)
![Image Description](/SystemDesign/Public/235.png)
![Image Description](/SystemDesign/Public/236.png)
![Image Description](/SystemDesign/Public/237.png)
![Image Description](/SystemDesign/Public/238.png)
![Image Description](/SystemDesign/Public/239.png)
![Image Description](/SystemDesign/Public/240.png)
![Image Description](/SystemDesign/Public/241.png)
![Image Description](/SystemDesign/Public/242.png)
![Image Description](/SystemDesign/Public/243.png)
![Image Description](/SystemDesign/Public/244.png)
![Image Description](/SystemDesign/Public/245.png)
![Image Description](/SystemDesign/Public/246.png)
![Image Description](/SystemDesign/Public/247.png)
![Image Description](/SystemDesign/Public/248.png)
![Image Description](/SystemDesign/Public/249.png)
![Image Description](/SystemDesign/Public/250.png)
![Image Description](/SystemDesign/Public/251.png)
![Image Description](/SystemDesign/Public/252.png)
![Image Description](/SystemDesign/Public/253.png)
![Image Description](/SystemDesign/Public/254.png)
![Image Description](/SystemDesign/Public/255.png)
![Image Description](/SystemDesign/Public/256.png)
![Image Description](/SystemDesign/Public/257.png)
![Image Description](/SystemDesign/Public/258.png)
![Image Description](/SystemDesign/Public/259.png)
![Image Description](/SystemDesign/Public/260.png)
![Image Description](/SystemDesign/Public/261.png)
![Image Description](/SystemDesign/Public/262.png)
![Image Description](/SystemDesign/Public/263.png)
![Image Description](/SystemDesign/Public/264.png)
![Image Description](/SystemDesign/Public/265.png)
![Image Description](/SystemDesign/Public/266.png)
![Image Description](/SystemDesign/Public/267.png)
![Image Description](/SystemDesign/Public/268.png)
![Image Description](/SystemDesign/Public/269.png)
![Image Description](/SystemDesign/Public/270.png)
![Image Description](/SystemDesign/Public/271.png)
![Image Description](/SystemDesign/Public/272.png)
![Image Description](/SystemDesign/Public/273.png)
![Image Description](/SystemDesign/Public/274.png)
![Image Description](/SystemDesign/Public/275.png)
![Image Description](/SystemDesign/Public/276.png)
![Image Description](/SystemDesign/Public/277.png)
![Image Description](/SystemDesign/Public/278.png)
![Image Description](/SystemDesign/Public/279.png)
![Image Description](/SystemDesign/Public/280.png)
![Image Description](/SystemDesign/Public/281.png)
![Image Description](/SystemDesign/Public/282.png)
![Image Description](/SystemDesign/Public/283.png)
![Image Description](/SystemDesign/Public/284.png)
![Image Description](/SystemDesign/Public/285.png)
![Image Description](/SystemDesign/Public/286.png)
![Image Description](/SystemDesign/Public/287.png)
![Image Description](/SystemDesign/Public/288.png)
![Image Description](/SystemDesign/Public/289.png)
![Image Description](/SystemDesign/Public/290.png)
![Image Description](/SystemDesign/Public/291.png)
![Image Description](/SystemDesign/Public/292.png)
![Image Description](/SystemDesign/Public/293.png)
![Image Description](/SystemDesign/Public/294.png)
![Image Description](/SystemDesign/Public/295.png)
![Image Description](/SystemDesign/Public/296.png)
![Image Description](/SystemDesign/Public/297.png)
![Image Description](/SystemDesign/Public/298.png)
![Image Description](/SystemDesign/Public/299.png)
![Image Description](/SystemDesign/Public/300.png)
![Image Description](/SystemDesign/Public/301.png)
![Image Description](/SystemDesign/Public/302.png)
![Image Description](/SystemDesign/Public/303.png)
![Image Description](/SystemDesign/Public/304.png)
![Image Description](/SystemDesign/Public/305.png)
![Image Description](/SystemDesign/Public/306.png)
![Image Description](/SystemDesign/Public/307.png)
![Image Description](/SystemDesign/Public/308.png)
![Image Description](/SystemDesign/Public/309.png)
![Image Description](/SystemDesign/Public/310.png)
![Image Description](/SystemDesign/Public/311.png)
![Image Description](/SystemDesign/Public/312.png)
![Image Description](/SystemDesign/Public/313.png)
![Image Description](/SystemDesign/Public/314.png)
![Image Description](/SystemDesign/Public/315.png)
![Image Description](/SystemDesign/Public/316.png)
![Image Description](/SystemDesign/Public/317.png)
![Image Description](/SystemDesign/Public/318.png)
![Image Description](/SystemDesign/Public/319.png)
![Image Description](/SystemDesign/Public/320.png)
![Image Description](/SystemDesign/Public/321.png)
![Image Description](/SystemDesign/Public/322.png)
![Image Description](/SystemDesign/Public/323.png)

- Where should this Rate Limit component lives in overall design

![Image Description](/SystemDesign/Public/324.png)
![Image Description](/SystemDesign/Public/325.png)
![Image Description](/SystemDesign/Public/326.png)
![Image Description](/SystemDesign/Public/327.png)
![Image Description](/SystemDesign/Public/328.png)
![Image Description](/SystemDesign/Public/329.png)
![Image Description](/SystemDesign/Public/330.png)
![Image Description](/SystemDesign/Public/331.png)
![Image Description](/SystemDesign/Public/332.png)
![Image Description](/SystemDesign/Public/333.png)
![Image Description](/SystemDesign/Public/334.png)
![Image Description](/SystemDesign/Public/335.png)
![Image Description](/SystemDesign/Public/336.png)
![Image Description](/SystemDesign/Public/337.png)
![Image Description](/SystemDesign/Public/338.png)
![Image Description](/SystemDesign/Public/339.png)
![Image Description](/SystemDesign/Public/340.png)
![Image Description](/SystemDesign/Public/341.png)
![Image Description](/SystemDesign/Public/342.png)
![Image Description](/SystemDesign/Public/343.png)
![Image Description](/SystemDesign/Public/344.png)
![Image Description](/SystemDesign/Public/345.png)
![Image Description](/SystemDesign/Public/346.png)
![Image Description](/SystemDesign/Public/347.png)
![Image Description](/SystemDesign/Public/348.png)
![Image Description](/SystemDesign/Public/349.png)
![Image Description](/SystemDesign/Public/350.png)
![Image Description](/SystemDesign/Public/350.png)
![Image Description](/SystemDesign/Public/351.png)
![Image Description](/SystemDesign/Public/352.png)
![Image Description](/SystemDesign/Public/353.png)
![Image Description](/SystemDesign/Public/354.png)
![Image Description](/SystemDesign/Public/355.png)
![Image Description](/SystemDesign/Public/356.png)
![Image Description](/SystemDesign/Public/357.png)
![Image Description](/SystemDesign/Public/358.png)
![Image Description](/SystemDesign/Public/359.png)

- We are not allowing Alan to access but still he can make the request and the redis busy by send too many request

![Image Description](/SystemDesign/Public/360.png)
![Image Description](/SystemDesign/Public/361.png)
![Image Description](/SystemDesign/Public/362.png)
![Image Description](/SystemDesign/Public/363.png)
![Image Description](/SystemDesign/Public/364.png)
![Image Description](/SystemDesign/Public/365.png)
![Image Description](/SystemDesign/Public/366.png)
![Image Description](/SystemDesign/Public/367.png)
![Image Description](/SystemDesign/Public/368.png)
![Image Description](/SystemDesign/Public/369.png)
![Image Description](/SystemDesign/Public/370.png)
![Image Description](/SystemDesign/Public/371.png)
![Image Description](/SystemDesign/Public/372.png)
![Image Description](/SystemDesign/Public/373.png)
![Image Description](/SystemDesign/Public/374.png)
![Image Description](/SystemDesign/Public/375.png)
![Image Description](/SystemDesign/Public/376.png)
![Image Description](/SystemDesign/Public/377.png)
![Image Description](/SystemDesign/Public/378.png)
![Image Description](/SystemDesign/Public/379.png)
![Image Description](/SystemDesign/Public/380.png)
![Image Description](/SystemDesign/Public/381.png)
![Image Description](/SystemDesign/Public/382.png)
![Image Description](/SystemDesign/Public/383.png)
![Image Description](/SystemDesign/Public/384.png)
![Image Description](/SystemDesign/Public/385.png)
![Image Description](/SystemDesign/Public/386.png)
![Image Description](/SystemDesign/Public/387.png)
![Image Description](/SystemDesign/Public/388.png)
![Image Description](/SystemDesign/Public/389.png)
![Image Description](/SystemDesign/Public/390.png)
![Image Description](/SystemDesign/Public/391.png)
![Image Description](/SystemDesign/Public/392.png)
![Image Description](/SystemDesign/Public/393.png)
![Image Description](/SystemDesign/Public/394.png)

- This process works for small service not large scale because our server is wating for 1 -2 s to get response
![Image Description](/SystemDesign/Public/395.png)
![Image Description](/SystemDesign/Public/396.png)

-  What happend when notification server crashes suddenly

![Image Description](/SystemDesign/Public/397.png)
![Image Description](/SystemDesign/Public/398.png)
![Image Description](/SystemDesign/Public/399.png)
![Image Description](/SystemDesign/Public/400.png)
![Image Description](/SystemDesign/Public/401.png)

- and if the worker crashes and the queue noticed the ticket never acknowledge on time, then queue simple hands to another worker

![Image Description](/SystemDesign/Public/402.png)
![Image Description](/SystemDesign/Public/403.png)
![Image Description](/SystemDesign/Public/404.png)
![Image Description](/SystemDesign/Public/405.png)
![Image Description](/SystemDesign/Public/406.png)
![Image Description](/SystemDesign/Public/407.png)
![Image Description](/SystemDesign/Public/408.png)
![Image Description](/SystemDesign/Public/409.png)
![Image Description](/SystemDesign/Public/410.png)
![Image Description](/SystemDesign/Public/411.png)
![Image Description](/SystemDesign/Public/412.png)
![Image Description](/SystemDesign/Public/413.png)

- copy of one event into many queues is called fan out

![Image Description](/SystemDesign/Public/414.png)
![Image Description](/SystemDesign/Public/415.png)
![Image Description](/SystemDesign/Public/416.png)
![Image Description](/SystemDesign/Public/417.png)
![Image Description](/SystemDesign/Public/418.png)
![Image Description](/SystemDesign/Public/419.png)
![Image Description](/SystemDesign/Public/420.png)
![Image Description](/SystemDesign/Public/421.png)
![Image Description](/SystemDesign/Public/422.png)
![Image Description](/SystemDesign/Public/423.png)

- Before the worker acknowledge  back to the queue the worker crashes

![Image Description](/SystemDesign/Public/424.png)
![Image Description](/SystemDesign/Public/425.png)
![Image Description](/SystemDesign/Public/426.png)
![Image Description](/SystemDesign/Public/427.png)
![Image Description](/SystemDesign/Public/428.png)
![Image Description](/SystemDesign/Public/429.png)
![Image Description](/SystemDesign/Public/430.png)
![Image Description](/SystemDesign/Public/431.png)
![Image Description](/SystemDesign/Public/432.png)

- The Note we put in shared storage is called idempotancy key


![Image Description](/SystemDesign/Public/433.png)
![Image Description](/SystemDesign/Public/434.png)
![Image Description](/SystemDesign/Public/435.png)
![Image Description](/SystemDesign/Public/436.png)
![Image Description](/SystemDesign/Public/437.png)
![Image Description](/SystemDesign/Public/438.png)
![Image Description](/SystemDesign/Public/439.png)
![Image Description](/SystemDesign/Public/440.png)
![Image Description](/SystemDesign/Public/441.png)
![Image Description](/SystemDesign/Public/442.png)

- If we get a notification flood due to some events then our queues keep growing, if the queue getting larger then it's a single to add more workers

![Image Description](/SystemDesign/Public/443.png)

- duplicates were never prevented in our design, queue still proceed duplicates we chosoe in our design atleast once delivery 

![Image Description](/SystemDesign/Public/444.png)
![Image Description](/SystemDesign/Public/445.png)

