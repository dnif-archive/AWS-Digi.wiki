# Dyanmic Dataset using HTTP API

***

## About HTTP API
HTTP is the protocol that allows for sending documents back and forth on the web. A protocol is a set of rules that determines which messages can be exchanged, and which messages are appropriate replies to others. Another common protocol is POP3, which you might use to fetch email on your hard disk.

In HTTP, there are two different roles: server and client. In general, the client always initiates the conversation; the server replies. HTTP is text based; that is, messages are essentially bits of text, although the message body can also contain other media. Text usage makes it easy to monitor an HTTP exchange.

HTTP messages are made of a header and a body. The body can often remain empty; it contains data that you want to transmit over the network, in order to use it according to the instructions in the header. The header contains metadata, such as encoding information; but, in the case of a request, it also contains the important HTTP methods. In the REST style, you will find that header data is often more significant than the body. 

![httpapi](https://user-images.githubusercontent.com/2355314/40469756-2ac85b96-5f4f-11e8-8ca4-ff29ec55c4eb.png)


### Get
GET is the simplest type of HTTP request method; the one that browsers use each time you click a link or type a URL into the address bar. It instructs the server to transmit the data identified by the URL to the client. Data should never be modified on the server side as a result of a GET request. In this sense, a GET request is read-only, but of course, once the client receives the data, it is free to do any operation with it on its own side - for instance, format it for display.

### Put
A PUT request is used when you wish to create or update the resource identified by the URL.

### Post
POST is used when the processing you wish to happen on the server should be repeated, if the POST request is repeated. In addition, POST requests should cause processing of the request body as a subordinate of the URL you are posting to.

***
## HTTP API with Python
1. Open terminal and write following command <br>
`ssh root@localhost -p 826` and enter password `tSV67BZ7bJKnme4` <br>
1. and write `supervisorctl status` <br>
you will get something like following
![dynamic](https://user-images.githubusercontent.com/2355314/40468365-dc17a032-5f4a-11e8-8519-86049ee0ac9c.png)

> **Note:** Both HTTPListener and HTTPSListener processes are in stopped state.
1. Enter `supervisorctl start httplistener` and `supervisorctl start httpslistener` <br>
Check supervisorctl status again you will see something like this:
![dynamic 3](https://user-images.githubusercontent.com/2355314/40468571-685f3ff0-5f4b-11e8-8e75-13ae1df80492.png)
1. Open browser
and enter `http://192.168.1.101:9234/json/hello` and in other tab `https://192.168.1.101:9236/json/hello`
also check `http://192.168.1.101:9234/json/receive` and `https://192.168.1.101:9236/json/receive` and you should get similar output like following:

> **Note:** You need to change IP according to CRIP that you mentioned in docker-compose.yml file other wise it will not work. Port 9234 and port 9236 are port number for service httplistener and httpslistener respectively.

![dynamic 4](https://user-images.githubusercontent.com/2355314/40468618-9190ae40-5f4b-11e8-9005-d91f0eecfc55.png)
![dynamic 5](https://user-images.githubusercontent.com/2355314/40468619-91c97b6c-5f4b-11e8-8219-fce3d2dbd3f9.png)
![dynamic 6](https://user-images.githubusercontent.com/2355314/40468620-9202e64a-5f4b-11e8-8c61-e8e2d994e01d.png)
![dynamic 7](https://user-images.githubusercontent.com/2355314/40468621-92e2de12-5f4b-11e8-8247-f801f129ba8a.png)

***

1. Lets Look at HTTP API using Python
Code Link [Here](https://github.com/dnif/AWS-Digi/blob/master/getpost.py)

![python code 1](https://user-images.githubusercontent.com/2355314/40470804-3c380108-5f52-11e8-8ace-69b01affe6cd.PNG)


First importing packages urllib,json,requests,re (regular expression)
saving url name from where we fetching data to variable name url. make sure to do changes in url1 replace my IP as per your localhost IP.

![python code 2](https://user-images.githubusercontent.com/2355314/40470805-3d362a94-5f52-11e8-9a30-760ad953bbe2.PNG)

Adding new element in each JSON data element i.e EvtLen and LogEvent and bringing data in consistent manner using regular expression to remove inconsid=stent data. Posting data to DNIF platform to get response code and post data.

Run python script: `python getpost.py`

![dynamic 15](https://user-images.githubusercontent.com/2355314/40468943-8d98c448-5f4c-11e8-8b21-e781c53b878e.png)

1. Open https://go.dnif.it
1. Write query `_fetch * from event limit 100` you can get your output.
![dynamic 12](https://user-images.githubusercontent.com/2355314/40468941-8d25ac60-5f4c-11e8-9e01-9a09e00989ca.png)


>**Note:** Make sure to start DNIF container, go to a10 directory and run `sudo docker-compose up` 

How dnif SSH works click [here](https://dnif.it/docs/guides/tutorials/access-dnif-container-via-ssh.html)
