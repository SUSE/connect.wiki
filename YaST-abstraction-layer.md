See [yast.rb](../../connect/blob/master/lib/suse/connect/yast.rb) for more details.

## Implemented methods

- [announce system](#announce-system)
- [update system](#update-system)
- [activate product](#activate-product)
- [upgrade product](#upgrade-product)
- [show product](#show-product)
- [check product activation](#product-activated?)
- [system migrations](#system-migrations)
- [system products](#system-products)
- [add service](#add-service)
- [remove service](#remove-service)
- [write config](#write-config)
- [import certificate](#import-certificate)
- [show sha1 fingerprint](#cert-sha1-fingerprint)
- [show sha256 fingerprint](#cert-sha256-fingerprint)
- [system status](#status)

## YaST constants
      # Define a constants which point to the constants used in SUSEConnect
      DEFAULT_CONFIG_FILE = SUSE::Connect::Config::DEFAULT_CONFIG_FILE
      DEFAULT_URL = SUSE::Connect::Config::DEFAULT_URL
      DEFAULT_CREDENTIALS_DIR = SUSE::Connect::Credentials::DEFAULT_CREDENTIALS_DIR
      GLOBAL_CREDENTIALS_FILE = SUSE::Connect::Credentials::GLOBAL_CREDENTIALS_FILE
      SERVER_CERT_FILE = SUSE::Connect::SSLCertificate::SERVER_CERT_FILE
      UPDATE_CERTIFICATES = SUSE::Connect::SSLCertificate::UPDATE_CERTIFICATES

### <a name="announce-system">Announce system</a>
#### announce_system(client_params = {}, distro_target = nil)
        # Announces the system to SCC / the registration server.
        # Expects a token / regcode to identify the correct subscription.
        # Additionally, distro_target should be set to avoid calls to Zypper.
        # Returns the system credentials from SCC.
        #
        # @param [Hash] client_params parameters to instantiate {Client}
        # @param [String] distro_target desired distro target
        #
        # @return [Array <String>] SCC / system credentials - login and password tuple


### <a name="update-system">Update system</a>
#### update_system(client_params = {}, distro_target = nil)
        # Updates the systems hardware info on the server
        # @param [Hash] client_params parameters to instantiate {Client}
        # @param [String] distro_target desired distro target
        #
        # @return [Array <String>] SCC / system credentials - login and password tuple

### <a name="activate-product">Activate product</a>
#### activate_product(product, client_params = {}, email = nil)
        # Activates a product on SCC / the registration server.
        # Expects product_ident parameter to be a hash identifying the product.
        # Requires a token / regcode except for free products/extensions.
        # Returns a service object for the activated product.
        #
        # @param [Remote::Product] product with identifier, arch and version defined
        # @param [Hash] client_params parameters to instantiate {Client}
        # @param [String] email email to which this activation should be connected to
        #
        # @return [Service] Service

### <a name="upgrade-product">Upgrade product</a>
#### upgrade_product(product, client_params = {})
        # Upgrades a product on SCC / the registration server.
        # Expects product_ident parameter to be a hash identifying the new product.
        # Token / regcode is not required. The new product needs to be available to the regcode the old
        # product was registered with, or be a free product.
        # Returns a service object for the new activated product.
        #
        # @param [Remote::Product] product with identifier, arch and version defined
        # @param [Hash] client_params parameters to instantiate {Client}
        #
        # @return [Service] Service


### <a name="show-product">Show product</a>
#### show_product(product, client_params = {})
        # Lists all available products for a system.
        # Accepts a parameter product_ident, which scopes the result set down to all
        # products for the system that are extensions to the specified product.
        # Gets the list from SCC and returns them.
        #
        # @param product [Remote::Product] product to list extensions for
        # @param [Hash] client_params parameters to instantiate {Client}
        #
        # @return [Product] {Product}s from registration server with all extensions included


### <a name="product-activated?">Check product activation</a>
#### product_activated?(product, client_params = {})
        # Checks if the given product is already activated in SCC
        # @param product [Remote::Product] product
        # @param [Hash] client_params parameters to instantiate {Client}
        #
        # @return Boolean


### <a name="system-migrations">System migrations</a>
#### system_migrations(products, client_params = {})
        # Lists all available upgrade paths for a given list of products
        # Accepts an array of products, and returns an array of possible
        # upgrade paths. An upgrade path is a list of products that may
        # be upgraded.
        #
        # @param [Array <Remote::Product>] the list of currently installed {Product}s in the system
        # @param [Hash] client_params parameters to instantiate {Client}
        #
        # @return [Array <Array <Remote::Product>>] the list of possible upgrade paths for the given {Product}s,
        #   where an upgrade path is an array of Remote::Product object.


### <a name="system-products">System products</a>
#### system_products(client_params = {})
        # Returns installed and activated products on the system
        # @param [Hash] client_params parameters to instantiate {Client}
        # @return [Array <Connect::Product>] the list of system products


### <a name="add-service">Add service</a>
#### add_service(service_url, service_name)
        # Forwards the service which should be added with zypper
        # @param [String] service_url the url from the service to add
        # @param [String] service_name the name of the service to add


### <a name="remove-service">Remove service</a>
#### remove_service(service_name)
        # Forwards the service names which should be removed with zypper
        # @param [String] service_name the name of the service to remove


### <a name="write-config">Write config</a>
#### write_config(client_params = {})
        # Writes the config file with the given parameters, overwriting any existing contents
        # Only persistent connection parameters (url, insecure) are written by this method
        # Regcode, language, debug etc are not
        # @param [Hash] client_params
        #  - :insecure [Boolean]
        #  - :url [String]


### <a name="import-certificate">Import certificate</a>
#### import_certificate(certificate)
        # Adds given certificate to trusted
        # @param certificate [OpenSSL::X509::Certificate]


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
