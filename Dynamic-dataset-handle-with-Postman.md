# Postman

***
Postman is a software for interacting with HTTP APIs. It presents you with a friendly GUI for constructing requests and reading responses. The people behind Postman also offer an add-on package called Jetpacks, which includes some automation tools and, most crucially, a Javascript testing library. This post will walk you through an example that uses those testing features. While they won't replace your focused unit tests, they do breathe new life into testing features from outside your applications. This makes it extremely valuable for functional testers or for developers who love to test outside-in.


***
Postman is useful whenever you want to push your data to DNIF platform. If your data is updated periodically then you don't want to consume your server memory by running some script continuously. Just get your updated JSON data and push it to DNIF platform through Postman. It will save your system memory and makes easier to data analysis.

## Get started with Postman

1. Install Postman in Ubuntu System. How to? Click [here](https://github.com/dnif/AWS-Digi/wiki/Postman-Installation--Guide)
1. Create account on Postman.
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

1. Open postman and select Request
![dynamic 8](https://user-images.githubusercontent.com/2355314/40468936-8b64abc4-5f4c-11e8-9ce2-2951dd6fa417.png)
1. Enter http://192.168.1.101:9234/json/receive and select **Post Method** also click on **body** select **raw** data type and content **application/json** Make sure to change your IP
![dynamic 9](https://user-images.githubusercontent.com/2355314/40468937-8b9d934e-5f4c-11e8-8a38-c1d9a4c808cd.png)
1. Copy Paste your JSON data and click on send button then click on header to check result
![dynamic 10](https://user-images.githubusercontent.com/2355314/40468939-8c14662c-5f4c-11e8-9172-65604a7e45c3.png)
![dynamic 11](https://user-images.githubusercontent.com/2355314/40468940-8cec93f8-5f4c-11e8-9505-dc54a8733ec5.png)

If result is Added then your Data is added to DNIF
1. Open https://go.dnif.it
1. Write query `_fetch * from event limit 100` you can get your output.
![dynamic 12](https://user-images.githubusercontent.com/2355314/40468941-8d25ac60-5f4c-11e8-9e01-9a09e00989ca.png)

>**Note:** Make sure to start DNIF container, go to a10 directory and run `sudo docker-compose up` 

How dnif SSH works click [here](https://dnif.it/docs/guides/tutorials/access-dnif-container-via-ssh.html)