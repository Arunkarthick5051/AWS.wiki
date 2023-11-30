* To control EC2 instances using Placement Group 
* There are three types of placement groups
> Cluster
      Cluster instances are low-latency placement groups in single AZ

          Pros: Good network connections (up to 100 Gbps latency within the instances)

          Cons: If the rack fails all the instances fail same time

      Use case:
               > Big Data
               > Which applications need low-latency

![image](https://github.com/Arunkarthick5051/AWS/assets/138747495/8f7ed043-4959-423b-a697-dbf402fb9d81)

![image](https://github.com/Arunkarthick5051/AWS/assets/138747495/019bb549-f68f-4eae-903f-f9b1d85b9fb6)


> Spread
      across underlying hardware 
      Max 7 instances per AZ
      For critical applications

          Pros:
                Span across AZs
                reduce the risk of failure 
                EC2s are different physical Hardware
         Cons:
                Limited 7 Per AZ
         Use Case:
                Applications need high availability
                Critical applications must be isolated with each instance to reduce the risk of failover

![image](https://github.com/Arunkarthick5051/AWS/assets/138747495/49edead3-5e79-40a3-a55a-39e3fd1d428c)

                 
> Partition 

            Spared instances across many partitions 
            Upto 7 Partitions per AZ
            Upto 100s of EC2 instances
            If the partition fails will not affect other partitions  

![image](https://github.com/Arunkarthick5051/AWS/assets/138747495/ce0ebca1-d824-415b-8c4a-e1078f470643)
