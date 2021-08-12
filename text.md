#!/bin/bash
#cp -ar  /opt/altair/pbsworks/2020.3/access/exec/pas/python /altair/pbs_access_modern_comm/momclientmodules/python2

export SHARED=/share/apps/mcm
if [ ! -d $SHARED ]
then 
	mkdir -m 755 -p $SHARED
fi

source /etc/pbsworks-pa.conf
cp -rp $PA_EXEC/joboperation/binaries/momclientmodules $SHARED

cp -rp $PA_EXEC/shared/thirdparty/python_binaries/python2_centos7_64.tar.gz $SHARED/momclientmodules
#unzip
cd $SHARED/momclientmodules
tar -zxvf python2_centos7_64.tar.gz
mv python python2
chmod 755 $SHARED

echo vi $PA_HOME/config/pas/conf/server.conf
echo service pbsworks-pa restart
