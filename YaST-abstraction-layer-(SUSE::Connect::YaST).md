## Implemented methods

- [announce system](#announce-system)
- [update system](#update-system)
- [activate product](#activate-product)
- [ha](#ha)

#### announce_system(client_params = {}, distro_target = nil)<a name="ha"></a>
placeholder

#### <a id="announce-system" name="announce-system"></a>
        # Announces the system to SCC / the registration server.
        # Expects a token / regcode to identify the correct subscription.
        # Additionally, distro_target should be set to avoid calls to Zypper.
        # Returns the system credentials from SCC.
        #
        # @param [Hash] client_params parameters to instantiate {Client}
        # @param [String] distro_target desired distro target
        #
        # @return [Array <String>] SCC / system credentials - login and password tuple

#### <a id="update-system" name="update-system">update_system(client_params = {}, distro_target = nil)</a>
        # Updates the systems hardware info on the server
        # @param [Hash] client_params parameters to instantiate {Client}
        # @param [String] distro_target desired distro target
        #
        # @return [Array <String>] SCC / system credentials - login and password tuple

#### <a name="activate-product">activate_product(product, client_params = {}, email = nil)</a>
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