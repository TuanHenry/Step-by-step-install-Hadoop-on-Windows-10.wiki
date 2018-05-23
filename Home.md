Welcome to the Step-by-step-install-Hadoop-on-Windows-10 wiki!
# Prepare: 
These softwares should be prepared to install Hadoop 2.8.0 on window 10 64bit<br>
1.	Download Hadoop  file hadoop-***.tar.gz  <br>
Link http://www-eu.apache.org/dist/hadoop/common/ <br>
Link 2.8.0 : <br>
Link 2.8.0 (configuartion 1-2-3-4-5: complete):<br>
2.	Install Java JDK 1.8.0 or late and install java under "C:\JAVA"<br>
Link  : http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

# Set up
Extract file Hadoop 2.8.0.tar.gz or Hadoop-2.8.0.zip and place under "C:\Hadoop-2.8.0".<br>
<image st 1>

Set the path HADOOP_HOME Environment variable on windows 10(see Step 1,2,3 and 4 below).<br>
<image st 2>

Set the path JAVA_HOME Environment variable on windows 10(see Step 1,2,3 and 4 below).<br>
<image st 3>

Next we set the Hadoop bin directory path and JAVA bin directory path.<br>
<img st 4>

Check either Java JDK is already installed on your system or not, use "Javac -version" to<br>
<img st 5>

# Configuration
1.	Edit file C:/Hadoop-2.8.0/etc/hadoop/core-site.xml, paste below xml paragraph and save this file.<br>
<configuration>    
<property>        
<name>fs.defaultFS</name>        
<value>hdfs://localhost:9000</value>   
 </property>
 </configuration>

2.	Rename "mapred-site.xml.template" to "mapred-site.xml" and edit this file C:/Hadoop2.8.0/etc/hadoop/mapred-site.xml, paste below xml paragraph and save this file.<br>
<configuration>   
 <property>
 <name>mapreduce.framework.name</name>       
 <value>yarn</value>   
 </property> 
</configuration>

3.	Create folder "data" under "C:\Hadoop-2.8.0"<br>
* Create folder "datanode" under "C:\Hadoop-2.8.0\data" <br>
* Create folder "namenode" under "C:\Hadoop-2.8.0\data"<br>
<image conf 1>

4.	Edit file C:\Hadoop-2.8.0/etc/hadoop/hdfs-site.xml, paste below xml paragraph and save this file.<br>
<configuration>    
<property>        
<name>dfs.replication</name>        
<value>1</value>    
</property>    
<property>        
<name>dfs.namenode.name.dir</name>        
<value>C:\hadoop-2.8.0\data\namenode</value>    
</property>    
<property>       
 <name>dfs.datanode.data.dir</name>        
<value>C:\hadoop-2.8.0\data\datanode</value>    
</property> 
</configuration>

5.	. Edit file C:/Hadoop-2.8.0/etc/hadoop/yarn-site.xml, paste below xml paragraph and save this file<br>
<configuration>    
<property>     
<name>yarn.nodemanager.aux-services</name>      <value>mapreduce_shuffle</value>   
 </property>   
<property>        <name>yarn.nodemanager.auxservices.mapreduce.shuffle.class</name>    <value>org.apache.hadoop.mapred.ShuffleHandler</value>   
 </property>
 </configuration>

6.	Edit file C:/Hadoop-2.8.0/etc/hadoop/hadoop-env.cmd by closing the command line "JAVA_HOME=%JAVA_HOME%" instead of set "JAVA_HOME=C:\Java\jdk-*.*.*" .<br>
<img conf 2>

# Hadoop Configuration
1.	Dowload file Hadoop Configuration.zip (Link: https://github.com/MuhammadBilalYar/HADOOP-INSTALLATION-ON-WINDOW10/blob/master/Hadoop%20Configuration.zip)<br>
2.	Delete file bin on C:\Hadoop-2.8.0\bin, replaced by file bin on file just download (from Hadoop Configuration.zip).<br>
3.	Open cmd and typing command "hdfs namenode –format" . You will see<br>
<img conf 3>

#Run HADOOP
1.	 Open cmd and change directory to "C:\Hadoop-2.8.0\sbin" and type "start-all.cmd" to start apache.<br>
<img run 1>
2.	Make sure these apps are running <br>
* Hadoop Namenode <br>
* Hadoop datanode <br>
* YARN Resourc Manager <br>
* YARN Node Manager<br>
<img run2>
