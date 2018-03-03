Welcome to the findMethodDependency wiki!
# Introduction

this code is used to find the method dependencies between jars.
We know that, classloader will load all jar in a romdam order, but in this way, there will be class conflicts happened online.
In order to avoid this running period class conflict, I wrote this tool.
with this tool, you can find your potential error before your app  is running online.

# usage help

## generate eclipse project by running:
        maven eclipse:eclipse
## package into all-in one jar by running:
        mvn assembly:assembly;
## run the jar:
        java -jar target/class-parse-tool-1.0-SNAPSHOT.jar [one or more jar files directories seperated by space]

