1) openstack 설치

yum install -y centos-release-openstack-queens (Openstack Queens 버전 다운로드)
(yum install -y https://rdoproject.org/repos/rdo-release.rpm) (Openstack 최신 버전 다운로드 할때)
(or yum install -y https://repos.fedorapeople.org/repos/openstack/openstack-newton/rdo-release-newton-5.noarch.rpm)
(or yum install -y centos-release-openstack-newton)

yum update -y (Openstack 업데이트)

yum install -y openstack-packstack (Openstack-Packstack 다운로드)
(allinone 설치 시 #packstack —allinone)

packstack --gen-answer-file /root/answers.txt (Openstack-Packstack 설치 설정값 파일 생성)

vi /root/answers.txt (Openstack-Packstack 설치 설정값 파일 조정)

CONFIG_DEFAULT_PASSWORD=openstack (변경)
CONFIG_NTP_SERVERS=kr.pool.ntp.org (변경) 
CONFIG_COMPUTE_HOSTS=172.25.0.10,172.25.0.11 (변경)
CONFIG_KEYSTONE_ADMIN_PW=openstack (변경)
CONFIG_CINDER_VOLUMES_SIZE=10G (변경)
CONFIG_NEUTRON_OVS_BRIDGE_MAPPINGS=extnet:br-ex (변경)
CONFIG_NEUTRON_OVS_BRIDGE_IFACES=br-ex:ens33 (변경)
CONFIG_NEUTRON_OVS_TUNNEL_IF=ens34 (변경)
CONFIG_PROVISION_DEMO=n (변경)
CONFIG_HORIZON_SSL=n (변경)

packstack --answer-file /root/answers.txt (Openstack-Packstack 설치 설정값에 따라 업데이트)

yum -y install openstack-utils (Openstack-Util 프로그램 설치)
openstack-status
openstack-service restart
