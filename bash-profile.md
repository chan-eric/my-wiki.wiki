export M2_HOME=/Users/Shared/apache-maven-3.5.0
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_73.jdk/Contents/Home

export PATH=$PATH:$M2_HOME/bin
export HADOOP_HOME=/usr/local/Cellar/hadoop/2.8.0
export HADOOP_CONF_DIR=$HADOOP_HOME/libexec/etc/hadoop
PATH=$(echo "$PATH" | awk -v RS=':' -v ORS=":" '!a[$1]++{if (NR > 1) printf ORS; printf $a[$1]}')

export GOPATH=/usr/local/Cellar/go/1.8.3/libexec
export PATH=$PATH:$GOPATH/bin
#export PATH=$PATH:$M2_HOME/bin
#export PATH=$PATH:$JAVA_HOME/bin

alias hstart="/usr/local/Cellar/hadoop/2.8.0/sbin/start-dfs.sh;/usr/local/Cellar/hadoop/2.8.0/sbin/start-yarn.sh"
alias hstop="/usr/local/Cellar/hadoop/2.8.0/sbin/stop-yarn.sh;/usr/local/Cellar/hadoop/2.8.0/sbin/stop-dfs.sh"
alias ls="ls -al"
alias hfs="hdfs dfs"
alias myaws="ssh ec2-user@ec2-13-59-61-132.us-east-2.compute.amazonaws.com"

export CLICOLOR=1
#export LSCOLORS=GxFxCxDxBxegedabagaced
export LSCOLORS=dxfxcxdxbxegedabagacad
#export LSCOLORS=ExFxBxDxCxegedabagacad
#export PS1='\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
export PS1="\[\033[36m\]\u\[\033[m\]@\[\033[32m\]\h:\[\033[33;1m\]\w\[\033[m\]\$ "