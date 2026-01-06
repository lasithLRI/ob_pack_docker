FROM wso2/wso2am:4.5.0

# Switch to root
USER root

# Install tools (Java already included in base image)
RUN apt-get update && apt-get install -y \
    vim \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Set APIM home
WORKDIR /home/wso2carbon/wso2am-4.5.0

# Copy Open Banking accelerator home
COPY ob_home/ ob_home/

# Run OB merge & configure
WORKDIR /home/wso2carbon/wso2am-4.5.0/ob_home/bin
RUN chmod +x merge.sh configure.sh \
    && ./merge.sh \
    && ./configure.sh

# Copy deployment.toml
COPY deployment.toml \
  /home/wso2carbon/wso2-config-volume/repository/conf/deployment.toml

# Copy MySQL JDBC driver
COPY lib/mysql-connector-j-8.0.31.jar \
  /home/wso2carbon/wso2am-4.5.0/repository/components/lib/

# Copy keystores (replace defaults)
COPY key-managers/wso2carbon.jks \
  /home/wso2carbon/wso2-config-volume/repository/resources/security/wso2carbon.jks

COPY key-managers/client-truststore.p12 \
  /home/wso2carbon/wso2-config-volume/repository/resources/security/client-truststore.p12


# Set working directory
WORKDIR /home/wso2carbon/wso2am-4.5.0

# Start APIM
ENTRYPOINT ["/home/wso2carbon/wso2am-4.5.0/bin/api-manager.sh"]
