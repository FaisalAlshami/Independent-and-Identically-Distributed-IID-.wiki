**Independent and Identically Distributed (IID)**

In federated learning, Independent and Identically Distributed (IID) is a property that refers to the data distribution of the participating clients.

**Independent** means that the data from each client is unrelated to those from other clients. This means that each client has its own unique set of data, and the data from one client does not depend on the data from other clients.

**Identically Distributed** means that the data from each client is drawn from the same probability distribution. This means that each client's data is similar to other clients' data in terms of the features and labels they contain.

Having IID data is essential in federated learning because it enables the central server to train a global model that can generalize well to new data. When the data from all clients are IID, the central server can combine the data from different clients to create a more diverse and representative dataset, improving the model's overall performance. However, training a model that performs well on all clients can be more challenging when the data is not IID, such as when some clients have more data than others or when the data from different clients have different distributions.

To assume we have MNIST dataset D with length 60K (60,000 images), and 10 (num_client=10) clients will participate in the training process. According to the IID principle, we will distribute D to all clients (10 clients) equally. The figure follows the distribution process based on IID settings. 
 
![image](https://user-images.githubusercontent.com/23058510/230212250-b29d4034-c14c-47c2-b934-0b0be31f8e6b.png)

Where each group is independent of other groups, and each all group has the same size and the same data structure
