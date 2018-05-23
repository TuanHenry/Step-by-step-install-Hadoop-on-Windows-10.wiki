Welcome to the Step-by-step-install-Hadoop-on-Windows-10 wiki!
# Prepare: 
Link file drive: https://drive.google.com/drive/folders/11OiHiXG7TrnVykSHM55BPuJBz6NfzAYr?usp=sharing <br>
These softwares should be prepared to install Hadoop 2.8.0 on window 10 64bit<br>
1.	Download Hadoop  file hadoop-***.tar.gz  <br>
Link http://www-eu.apache.org/dist/hadoop/common/ <br>
Link 2.8.0 : https://drive.google.com/open?id=1GXerpBy5Nhpwv6YWsVIyc-RDY7-rtwyv <br>
Link 2.8.0 (configuartion 1-2-3-4-5: complete):https://drive.google.com/open?id=1myt-pUUXE8vO4X4lcwdVif25NvuuvNf0<br>
2.	Install Java JDK 1.8.0 or late and install java under "C:\Java"<br>
Link  : http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

# Set up
Extract file Hadoop 2.8.0.tar.gz or Hadoop-2.8.0.zip and place under "C:\Hadoop-2.8.0".<br>
![](https://github.com/TuanHenry/Step-by-step-install-Hadoop-on-Windows-10/blob/master/DataHadoopWindows/imagesT/st-1.jpg)

Set the path HADOOP_HOME Environment variable on windows 10(see Step 1,2,3 and 4 below).<br>
![](https://github.com/TuanHenry/Step-by-step-install-Hadoop-on-Windows-10/blob/master/DataHadoopWindows/imagesT/st-2.jpg)



Set the path JAVA_HOME Environment variable on windows 10(see Step 1,2,3 and 4 below).<br>
![](https://github.com/TuanHenry/Step-by-step-install-Hadoop-on-Windows-10/blob/master/DataHadoopWindows/imagesT/st-3.jpg)

Next we set the Hadoop bin directory path and JAVA bin directory path.<br>
![](https://github.com/TuanHenry/Step-by-step-install-Hadoop-on-Windows-10/blob/master/DataHadoopWindows/imagesT/st-4.jpg)

Check either Java JDK is already installed on your system or not, use "Javac -version" to<br>
![](https://github.com/TuanHenry/Step-by-step-install-Hadoop-on-Windows-10/blob/master/DataHadoopWindows/imagesT/st-5.jpg)

# Configuration
1.	Edit file C:/Hadoop-2.8.0/etc/hadoop/core-site.xml, paste below xml paragraph and save this file.<br>
> &lt;configuration&gt;    
> &emsp; &lt;property&gt;        
> &emsp;&emsp; &lt;name&gt;fs.defaultFS&lt;/name&gt;        
> &emsp;&emsp;&lt;value&gt;hdfs://localhost:9000&lt;/value&gt;   
> &emsp; &lt;/property&gt;<br>
>  &lt;/configuration&gt; 

2.	Rename "mapred-site.xml.template" to "mapred-site.xml" and edit this file C:/Hadoop2.8.0/etc/hadoop/mapred-site.xml, paste below xml paragraph and save this file.<br>
> &lt;configuration&gt;   <br>
> &emsp;&lt;property&gt;<br>
> &emsp; &emsp; &lt;name&gt;mapreduce.framework.name&lt;/name&gt;   
> &emsp; &emsp; &lt;value&gt;yarn&lt;/value&gt;   <br>
>  &emsp;&lt;/property&gt; <br>
> &lt;/configuration&gt;<br>


3.	Create folder "data" under "C:\Hadoop-2.8.0"<br>
* Create folder "datanode" under "C:\Hadoop-2.8.0\data" <br>
* Create folder "namenode" under "C:\Hadoop-2.8.0\data"<br>
![](https://github.com/TuanHenry/Step-by-step-install-Hadoop-on-Windows-10/blob/master/DataHadoopWindows/imagesT/conf-1.jpg)

4.	Edit file C:\Hadoop-2.8.0/etc/hadoop/hdfs-site.xml, paste below xml paragraph and save this file.<br>
> &lt;configuration&gt;    <br>
> &emsp;&lt;property&gt;         <br>
> &emsp; &emsp;&lt;name&gt;dfs.replication&lt;/name&gt;      
> &emsp; &emsp;&lt;value&gt;1&lt;/value&gt;     <br>
> &emsp;&lt;/property&gt;     <br>
> &emsp;&lt;property&gt;         <br>
> &emsp; &emsp;&lt;name&gt;dfs.namenode.name.dir&lt;/name&gt;        <br> 
> &emsp; &emsp;&lt;value&gt;C:\hadoop-2.8.0\data\namenode&lt;/value&gt;     <br>
> &emsp;&lt;/property&gt;     <br>
> &emsp;&lt;property&gt;        <br>
> &emsp; &emsp; &lt;name&gt;dfs.datanode.data.dir&lt;/name&gt;         <br>
> &emsp; &emsp;&lt;value&gt;C:\hadoop-2.8.0\data\datanode&lt;/value&gt;     <br>
> &emsp;&lt;/property&gt;  <br>
> &lt;/configuration&gt; 


5.	. Edit file C:/Hadoop-2.8.0/etc/hadoop/yarn-site.xml, paste below xml paragraph and save this file<br>
> &lt;configuration&gt;    <br>
> &emsp; &lt;property&gt;     <br>
> &emsp; &emsp; &lt;name&gt;yarn.nodemanager.aux-services&lt;/name&gt;     
>  &emsp; &emsp; &lt;value&gt;mapreduce_shuffle&lt;/value&gt;   <br>
> &emsp;  &lt;/property&gt;   <br>
> &emsp; &lt;property&gt;    <br>
> &emsp; &lt;name&gt;yarn.nodemanager.auxservices.mapreduce.shuffle.class&lt;/name&gt;   <br>
>  &emsp; &lt;value&gt;org.apache.hadoop.mapred.ShuffleHandler&lt;/value&gt;   <br>
> &emsp;  &lt;/property&gt;<br>
>  &lt;/configuration&gt;<br>


6.	Edit file C:/Hadoop-2.8.0/etc/hadoop/hadoop-env.cmd by closing the command line "JAVA_HOME=%JAVA_HOME%" instead of set "JAVA_HOME=C:\Java\jdk-*.*.*" .<br>
![](https://github.com/TuanHenry/Step-by-step-install-Hadoop-on-Windows-10/blob/master/DataHadoopWindows/imagesT/conf-2.jpg)

# Hadoop Configuration
1.	Dowload file Hadoop Configuration.zip (Link: https://drive.google.com/file/d/1AMqV4F5ybPF4ab4CeK8B3AsjdGtQCdvy/view?usp=sharing )<br>
2.	Delete file bin on C:\Hadoop-2.8.0\bin, replaced by file bin on file just download (from Hadoop Configuration.zip).<br>
3.	Open cmd and typing command "hdfs namenode –format" . You will see<br>
![](https://github.com/TuanHenry/Step-by-step-install-Hadoop-on-Windows-10/blob/master/DataHadoopWindows/imagesT/conf-3.jpg)

# Run HADOOP
1.	 Open cmd and change directory to "C:\Hadoop-2.8.0\sbin" and type "start-all.cmd" to start apache.<br>

2.	Make sure these apps are running <br>
* Hadoop Namenode <br>
* Hadoop datanode <br>
* YARN Resourc Manager <br>
* YARN Node Manager<br>
![](https://github.com/TuanHenry/Step-by-step-install-Hadoop-on-Windows-10/blob/master/DataHadoopWindows/imagesT/run.jpg)

Video Demo Word Count Program with Map Reduce and Java: https://youtu.be/fsjDcHlhaw4