FROM wso2/wso2is:7.1.0

# Switch to root for installations
USER root

# Install vim (optional)
RUN apt-get update && apt-get install -y \
    openjdk-11-jdk \
    vim \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

    ENV JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
    ENV PATH=$JAVA_HOME/bin:$PATH

WORKDIR /home/wso2carbon/wso2is-7.1.0

# Copy OB configs and scripts
COPY ob_home/ ob_home/


# Run OB merge & configure
WORKDIR /home/wso2carbon/wso2is-7.1.0/ob_home/bin
RUN chmod +x merge.sh configure.sh \
    && ./merge.sh \
    && ./configure.sh

# Copy deployment.toml
COPY deployment.toml /home/wso2carbon/wso2is-7.1.0/repository/conf/deployment.toml
COPY lib/mysql-connector-j-8.0.31.jar /home/wso2carbon/wso2is-7.1.0/repository/components/lib/

COPY key-managers/wso2carbon.p12 \
  /home/wso2carbon/wso2-config-volume/repository/resources/security/wso2carbon.p12

COPY key-managers/client-truststore.p12 \
  /home/wso2carbon/wso2-config-volume/repository/resources/security/client-truststore.p12



WORKDIR /home/wso2carbon/wso2is-7.1.0

ENTRYPOINT ["/home/wso2carbon/wso2is-7.1.0/bin/wso2server.sh"]
