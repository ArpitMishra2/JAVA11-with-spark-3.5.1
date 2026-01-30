⭐ Author
Arpit Mishra
Learning Data Engineering 🚀

If this helped, give the repo a ⭐


# JAVA11-with-spark-3.5.1
Follow the step as written here

🚀 Install Java 11 & PySpark (Spark 3.5.1) on macOS

A simple guide to install Java 11 and PySpark (Spark 3.5.1) on macOS.


☕ Install Java 11
brew install openjdk@11
sudo ln -sfn /opt/homebrew/opt/openjdk@11/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-11.jdk


Set environment variables:

nano ~/.zshrc


Add:

export JAVA_HOME=$(/usr/libexec/java_home -v11)
export PATH=$JAVA_HOME/bin:$PATH


Reload:

source ~/.zshrc


Verify:

java -version

🔥 Install PySpark (Spark 3.5.1)
pip3 install pyspark==3.5.1


Find PySpark path:

find / -name pyspark 2>/dev/null | head -n 3


Add to PATH (example):

export PATH=/Library/Frameworks/Python.framework/Versions/3.11/bin:$PATH


Reload:

source ~/.zshrc

▶️ Run PySpark
pyspark


Test:

spark.range(5).show()

⚠️ Note

WARN NativeCodeLoader is normal on macOS and can be ignored.

✅ Final Check
java -version
pyspark



