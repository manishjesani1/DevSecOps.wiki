## Problem Statement

- Take a sample maven-based java application and try to compile it.
- Execute OWASP dependency check to download the CVE database.
- Scan the application dependencies for vulnerabilities and create an HTML report for the same.

## Solution: Compile Project

- Take a sample maven-based java application and try to compile it.

https://github.com/opstree/spring3hibernate.git

**Step1: First install openjdk-11-jdk**

```shell
sudo apt-get install openjdk-11-jdk -y
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab4/1.png)

**Step2: Then install maven**

```shell
sudo apt-get install maven -y
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab4/2.png)

**Step3: Let's clone the repository spring3hibernate**

![](git clone https://github.com/opstree/spring3hibernate.git)

**Step4: Let's compile the project**

```shell
mvn compile
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab4/5.png)

## Solution: Download dependency-check

https://jeremylong.github.io/DependencyCheck/dependency-check-cli/index.html

For Linux, it can be installed using brew.

Install brew using script Second command add its path to the environment so you can execute it

```shell
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
```

Install owasp-dependency using command

```shell
brew install dependency-check
```

Execute to check help option of dependency-check

```shell
dependency-check -h
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab4/10.png)

Dependency check always checks for update with central database until explicitly skipped it with --noupdate.

There is no direct option to download updates only.

We can give execute the scan with minimal details

```shell
dependency-check --project "Spring 3" --scan "spring3hibernate"
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab4/11.png)

## Solution: Scan the project and generate the report

To start a scan and create a HTML report

We need to execute mvn package to create the spring3hibernate.war as well.

It has an archive analyzer and jar analyzer.

i.e Archive Analyzer -> Zip archive format (*.zip, *.ear, *.war, *.jar, *.sar, .apk, .nupkg); -> Tape Archive Format (.tar); Gzip format (.gz, .tgz); -> Bzip2 format (.bz2, .tbz2); RPM format (.rpm)

```shell
mvn package
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab4/15.png)

Execute the scan

```shell
dependency-check --project "spring3hibernate" --scan  spring3hibernate/ --format HTML
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab4/18.png)