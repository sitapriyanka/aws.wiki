* *Q. How does AWS Lambda secure my code?
* *A. What Lambda does is, it stores the code in the Amazon S3 and encrypts it when it is resting. AWS Lambda is known to perform an additional integrity check while the code is running.

* *Q. What is **scaling**?
* *A. When the load on your system increases there is a need to scale it either we can perform** Horizontal scaling** or **vertical scaling**. 
* **Horizontal Scaling** is spinning up new servers of the same type and divert load to them. 
* **Vertical scaling** means to increase the capacity of the system so that it can handle the required load.
* in **Autoscaling **..without manual interaction AWS spins up new servers when the load increases and shut down the servers when the load decreases. 
* **Scale-out**- is nothing but horizontal scaling. 
* **scale-up** - is vertical scaling.

* *Is the infrastructure accessible on which the AWS Lambda runs?
* *No. As AWS Lambda starts operating the compute infrastructure on behalf of the user,  the foundation on which AWS Lambda runs is not accessible. It allows Lambda to apply security patches, perform health checks, and work out other routine maintenance.

* *Can I use packages with AWS Lambda?
* *Absolutely yes! You can efficiently use custom as well as NPM packages to be precise.

* *Disadvantage of serverless aproach?
* *These services are completely depends on vendor. If there are any issues from vendor side we have least control over it.


