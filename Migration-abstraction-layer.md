See [migration.rb](../../connect/blob/master/lib/suse/connect/migration.rb) for more details.

## Implemented methods

- [system products](#system-products)
- [add service](#add-service)
- [remove service](#remove-service)
- [enable repository](#enable-repository)
- [disable repository](#disable-repository)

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


### <a name="enable-repository">Enable Repository</a>
#### enable_repository(repository_name)
        # TBD

### <a name="disable-repositor">Disbale Repository</a>
#### disable_repository(repository_name)
        # TBD

