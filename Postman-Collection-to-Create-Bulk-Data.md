Using Postman Runner it is possible to create bulk data in any environment, such as creating a bunch of test results or patients.

## Downloads
* [Postman](https://www.postman.com/downloads/) 
* [Environment](https://gist.github.com/BobanL/037c68cbff3c4ade695523be67ab5b0c)
  * Contains a base dev environment. See [the steps to setup other environments.](#adding-additional-environments)
* [Collection](https://gist.github.com/BobanL/c1a3f71f19d4a1472e13d83f0e69a6a0)
  * Contains requests for creating test events & creating facilities

## Setting up Postman environment
View the [instructions](https://learning.postman.com/docs/getting-started/importing-and-exporting-data/#importing-postman-data) to import the environment & collection into postman.

Basically, you can import the environment & collection using the import button seen below.
![image](https://user-images.githubusercontent.com/10108172/204654341-095c45bd-6d23-4a6b-ab5e-b5145ba4fc08.png)

The `token` variable will need to be updated frequently as the token expires within a few hours.
![image](https://user-images.githubusercontent.com/10108172/204665714-fe183b22-b82f-4718-91f5-9a6fe8d9385a.png)

The `token` can be fetched from the browser's local storage.
![image](https://user-images.githubusercontent.com/10108172/204665733-aae80394-2578-473c-ad9a-e8c1c6e39a5f.png)


## Adding additional environments
Values in each environment will vary. 
![image](https://user-images.githubusercontent.com/10108172/204665865-7a221ca8-be47-4da0-901a-54c1a212b9c4.png)
One way to fetch those values is to inspect the network calls and use those values to populate the environments in postman.
![image](https://user-images.githubusercontent.com/10108172/204667427-3ebac425-a7dc-404a-b7c8-96b24108d6b4.png)


## Using the runner for bulk requests
View the [general instructions](https://learning.postman.com/docs/running-collections/intro-to-collection-runs/) for using the postman runner.

Open the runner tab or press the run collection button on the Collection overview. 
![image](https://user-images.githubusercontent.com/10108172/204657166-390a7dbe-3612-4055-87c3-a11de046effc.png)
![image](https://user-images.githubusercontent.com/10108172/204668533-11b1ad66-a713-437c-8d5a-a1009c850e1e.png)
Select or Drag & Drop the requests to be run. Set the number of iterations and delay (not required). 🚀 
![image](https://user-images.githubusercontent.com/10108172/204668901-aac3ffa7-efe9-4561-a99e-47314bbacdb1.png)
![image](https://user-images.githubusercontent.com/10108172/204669372-f7bf8e17-a986-429b-8500-4bd782054b13.png)