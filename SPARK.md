### Installing Jupyter Notetbook 

Installation Steps:
Install Jupiter i.e anaconda  
  
    https://docs.anaconda.com/anaconda/install/mac-os/ 

Install Scala
       
    brew install scala
    
Install Spark

       brew install apache-spark
       try below command
       spark-shell

SET Environment Variables 

     export SPARK_HOME=/usr/local/Cellar/apache-spark/2.0.1/libexec
     export PYTHONPATH=/usr/local/Cellar/apache-spark/2.0.1/libexec/python/:$PYTHONP$

Install Spylon Package 

      pip install spylon-kernel 
      python -m spylon_kernel install 

Run the below in terminal

	Jupiter notebook or IPython notebook
	It will start running on http://localhost:8888  
'