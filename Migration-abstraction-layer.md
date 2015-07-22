See [migration.rb](../../connect/blob/master/lib/suse/connect/migration.rb) for more details.

## Implemented methods

- [system products](#system-products)
- [add service](#add-service)
- [remove service](#remove-service)

### <a name="system-products">System products</a>
#### system_products(client_params = {})
        # Returns installed and activated products on the system
        # @param [Hash] client_params parameters to instantiate {Client}
        # @return [Array <OpenStruct>] the list of system products


### <a name="add-service">Add service</a>
#### add_service(service_url, service_name)
        # Forwards the service which should be added with zypper
        # @param [String] service_url the url from the service to add
        # @param [String] service_name the name of the service to add


### <a name="remove-service">Remove service</a>
#### remove_service(service_name)
        # Forwards the service names which should be removed with zypper
        # @param [String] service_name the name of the service to remove


### <a name="cert-sha1-fingerprint">Show SHA-1 certificate fingerprint</a>
#### cert_sha1_fingerprint(certificate)
        # Provides SHA-1 fingerprint of given certificate
        # @param certificate [OpenSSL::X509::Certificate]


### <a name="cert-sha256-fingerprint">Show SHA-256 certificate fingerprint</a>
#### cert_sha256_fingerprint(certificate)
        # Provides SHA-256 fingerprint of given certificate
        # @param certificate [OpenSSL::X509::Certificate]


### <a name="status">System status</a>
#### status(client_params)
        # Provides access to current system status in terms of activated products
        # @param [Hash] client_params parameters to instantiate {Client}


## Missing methods
Please add methods you would like to have in this layer
* hallo(name) # Combines the 'Hello' string with given name @return String 'Hello #{name}'
