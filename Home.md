# Azure HDInsight
### Create an HDInsight cluster
1.Sign in to the [Azure portal](https://portal.azure.com/).

2.Select **NEW** on the menu.

[![2.png](https://s18.postimg.org/hyu7el4zd/image.png)](https://postimg.org/image/v2zrr9x11/)

3.Select **Intelligence + analytics**, then select **HDInsight**.

[![1.png](https://s14.postimg.org/nmtgy0r1d/image.png)](https://postimg.org/image/y9na3fz6l/)

4.Fill the Cluster Name, choose your Subscription. In Cluster Configuration, choose **Cluster Type: Hadoop**, **Operation System : Windows**.

[![3.png](https://s22.postimg.org/yv8arb4z5/image.png)](https://postimg.org/image/z7zoxhn8t/)

5.Under Credentials, create your cluster login username and password, then choose YES under Enable Remote Desktop. Create Data Source, choose Cluster Size, create Resource group, then click Create.

[![5.png](https://s32.postimg.org/com31b7k5/image.png)](https://postimg.org/image/bmbwiroqp/)

6.Once the development of your cluster finished, you can see the Overview of the cluster.

[![QQ图片20170213143223.png](https://s2.postimg.org/a0wr1bgax/QQ_20170213143223.png)](https://postimg.org/image/3n7ny2bet/)

(For detailed information about managing Windows-based Hadoop clusters in HDInsight, see [Microsoft Documentation](https://docs.microsoft.com/en-us/azure/hdinsight/hdinsight-administer-use-management-portal#connect-to-clusters-using-rdp))
## Submit a pig job script to the cluster and execute it


## Transferring results of the pig job to a blob storage
## Deleting the HDInsight cluster

To delete the cluster, click **Delete** under the cluster Overview page. Then click **Yes**.
[![QQ图片20170213150052.png](https://s31.postimg.org/ynrdtkdbf/QQ_20170213150052.png)](https://postimg.org/image/hzzvr2ijr/)