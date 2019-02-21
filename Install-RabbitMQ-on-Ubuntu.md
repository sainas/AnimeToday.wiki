#### Install rabbitmp

```
pip install apache-airflow[rabbitmq]

wget -O - "https://github.com/rabbitmq/signing-keys/releases/download/2.0/rabbitmq-release-signing-key.asc" | sudo apt-key add -


```

On Ubuntu 18.04 that can be done by modifying the command in the above example like so:

```
sudo tee /etc/apt/sources.list.d/bintray.rabbitmq.list <<EOF
deb https://dl.bintray.com/rabbitmq-erlang/debian bionic erlang
deb https://dl.bintray.com/rabbitmq/debian bionic main
EOF
```

and on Ubuntu 16.04 it would be

```
sudo tee /etc/apt/sources.list.d/bintray.rabbitmq.list <<EOF
deb https://dl.bintray.com/rabbitmq-erlang/debian xenial erlang
deb https://dl.bintray.com/rabbitmq/debian xenial main
EOF
```

After updating the list of apt sources it is necessary to run apt-get update:

```
sudo apt-get update
```

Then packages can be installed just like with the standard Debian repositories:

```
sudo apt-get install rabbitmq-server
```

Following commands may need sudo

```
rabbitmqctl add_user admin rabbitmq
rabbitmqctl add_vhost airflow-rabbitmq
rabbitmqctl set_user_tags admin airflow-rabbitmq
rabbitmqctl set_permissions -p airflow-rabbitmq admin ".*" ".*" ".*"
rabbitmq-plugins enable rabbitmq_management # no usage
```
And Then set username and password
