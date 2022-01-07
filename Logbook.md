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
# 2021-12-30
Everything was working in local environment, but if we put them to docker, they will return 500. It was mean something wrong in back-end. It lacked error prompt, hence we hard to located where was wrong. Fortunately, we found a way to show errors, we could config apache2.conf, let it to show php error. We found there are some PHP extension missing. We searched how to installed PHP extension in the Internet, it provide lots of way, but none could working, because we use docker ubuntu, it only provide some integral tools. Howevery, after searching for a long time, we found a usefully information, we could just use `apt install php5.6-xxx` command to install extension. These promeblems puzzle us for 4 day, finally we fix it, and we will use 1 or 2 days to finish docker work, and start to build main web site, it will be much easier.
# 2021-12-30
Finish dockerfile sql injection, sql injection with waf, and both of them can running successfully.
# 2021-12-31
Finsish dockerfile sql blind injection, sql injection advance, and both of them can running successfully. We need more time to make dockerfile, becasue we need some time to design vulnerabilities details, although we already know how vulnerabilities work.
# 2022-01-03
So far, we already finish all targets, include SQL Injection, SQL Injection with WAF, SQL blind-Injection, SQL Injection Advance, Command Injection, CSRF, DOM XSS, Reflected XSS, Stored XSS and Upload Trojan. All of them have their own dockerfile and they are all runable. Next step we will work for build main website, it should be more simpler.
#2022-01-05
Meeting with Professor Xu, we showed our project.
#2022-01-06
We finish interface document and start to code front-end.
