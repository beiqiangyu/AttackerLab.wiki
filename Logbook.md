# 2021-12-21
Finish draft of the project plan. Identifies intended outcomes and project scope. There is a git model design to managing code. And we draw a particular Gantt chart to show the project timeline.
# 2021-12-22
Qingfei start to design webpages
# 2021-12-23
Group meeting in MS team. We disscuss how interaction between front-end and back-end. We decide separate front-end and back-end. Front-end need send requests to back-end, then back-end responed it. We define a common transfer format that is 
`{`
    `"code": 200,`
    `"data": {`
        `xxxx`
    `}`
`}`
code used to describe responed status, it could be success(200)or failure(400).
data used to store some messages that needs to be transferred to the front-end.
# 2021-12-24
Hire an database server, database address: rm-bp1o9wwnugfm8cmta.mysql.rds.aliyuncs.com:3306. It allow access from local area network only due to some security problems. Therefore there is a tempporary databases setted up on local virtual machine for help to developing.
Decide use Mybatis Plus framework to operate database in back-end.
# 2021-12-25
There are 10 targets was designed, we made 10 runable back-end by PHP, next step we will put them to Docker.
# 2021-12-26
We was writing dockerfile for build docker images. Howevery, we met promblems, we required MySQL 5.x version, the it only provided MySQL 8.x version for apt-get install, we had to install it manually. There are much dependences must manually install too, we tried build images many times, finally it was work.


