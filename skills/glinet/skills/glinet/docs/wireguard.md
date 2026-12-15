> Source: https://docs.gl-inet.com/router/en/4/interface_guide/wireguard_client



<a href="../../faq/" class="md-nav__link"><span class="md-ellipsis"> FAQ </span></a> <span class="md-nav__icon md-icon"></span>


<a href="../../tutorials/" class="md-nav__link"><span class="md-ellipsis"> Tutorials </span></a> <span class="md-nav__icon md-icon"></span>


<a href="../" class="md-nav__link"><span class="md-ellipsis"> Interface Guide </span></a> <span class="md-nav__icon md-icon"></span>


<a href="../wireguard_server/" class="md-nav__link"><span class="md-ellipsis"> WireGuard Server </span></a>

<a href="../expressvpn_activation_guide/" class="md-nav__link"><span class="md-ellipsis"> ExpressVPN Activation </span></a>


<a href="../../features_update/" class="md-nav__link"><span class="md-ellipsis"> Features Update </span></a> <span class="md-nav__icon md-icon"></span>


<a href="../../video_library/" class="md-nav__link"><span class="md-ellipsis"> Video Library </span></a> <span class="md-nav__icon md-icon"></span>


<a href="../../downloads/" class="md-nav__link"><span class="md-ellipsis"> Downloads </span></a>


# Set Up WireGuard Client on GL.iNet Routers<a href="#set-up-wireguard-client-on-glinet-routers" class="headerlink" title="Permanent link">¶</a>

The content on this page applies to firmware v4.7 and later. If your device is running a different firmware version, use the selector below to switch to the corresponding guide.


- [Firmware v4.6 and earlier](../wireguard_client_v4.6/)


------------------------------------------------------------------------

WireGuard® is an extremely simple yet fast and modern VPN that utilizes state-of-the-art cryptography. It aims to be faster, simpler, leaner, and more useful than IPsec, while avoiding the massive headache. It intends to be considerably more performant than OpenVPN.

To set up WireGuard client on a GL.iNet router, watch this video or refer to the steps below.


# An error occurred.


Unable to execute JavaScript.


------------------------------------------------------------------------

On the left side of the web Admin Panel, go to **VPN** -\> **VPN Client Profile** and select the **WireGuard** tab in the upper right corner. On firmware v4.7 or v4.8, go to **VPN** -\> **WireGuard Client**.

GL.iNet routers offer built-in WireGuard support for the following VPN providers. If you have an active subscription, select your VPN provider below to quickly locate the step-by-step instructions.

- [Set Up AzireVPN](#set-up-azirevpn)
- [Set Up Hide.me](#set-up-hideme)
- [Set Up IPVanish](#set-up-ipvanish)
- [Set Up Mullvad](#set-up-mullvad)
- [Set Up NordVPN](#set-up-nordvpn)
- [Set Up PIA (Private Internet Access)](#set-up-pia-private-internet-access)
- [Set up PureVPN](#set-up-purevpn)
- [Set Up Surfshark](#set-up-surfshark)
- [Set Up Windscribe](#set-up-windscribe)
- [Set Up X-VPN](#set-up-x-vpn)

If you subscribe to another WireGuard service provider, download a configuration file from its website, then upload it to your router to connect to the VPN. See the step-by-step instructions below.

- [Set Up WireGuard Client Manually (for other providers)](#set-up-wireguard-client-manually-for-other-providers)

## Set Up AzireVPN<a href="#set-up-azirevpn" class="headerlink" title="Permanent link">¶</a>

<a href="https://www.azirevpn.com/aff/9x7wisg4" target="_blank">AzireVPN</a> is privacy-minded VPN service providing secure, modern and robust tunnels such as WireGuard.

Watch this video to set up AzireVPN on GL.iNet routers via the web Admin Panel or mobile app.


# An error occurred.


Unable to execute JavaScript.


Or follow the steps below to set up AzireVPN via web Admin Panel.

In the web Admin Panel, go to **VPN** -\> **VPN Client Profile**. Select the **WireGuard** tab and click **AzireVPN**.

1.  Enter your AzireVPN **Username** and **Password** (i.e., the credentials you use to sign in to AzireVPN), then click **Save and Continue**. It will generate configuration files for each server.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_azirevpn/azirevpn1.png" class="glboxshadow" alt="azirevpn login" />

2.  Start a connection.

    Click the three-dot icon next to your preferred server and select **Start** to establish a connection.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_azirevpn/azirevpn2-1.png" class="glboxshadow" alt="azirevpn start" />

    Once connected, a green dot will appear next to the configuration file.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_azirevpn/azirevpn2-2.png" class="glboxshadow" alt="azirevpn connected" />

    You can also check the VPN connection details on the **VPN Dashboard**.

3.  Update servers.

    You can click **Update Servers** to obtain the latest available server list, avoiding connection failures caused by server maintenance or shutdown.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_azirevpn/azirevpn3.png" class="glboxshadow" alt="azirevpn update servers" />

4.  Go renew.

    If you click **Go Renew**, you will be directed to the official website to renew your subscription.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_azirevpn/azirevpn4.png" class="glboxshadow" alt="azirevpn go renew" />

5.  Delete configurations.

    Click the gear icon on the right and select **Delete Configurations** to enter selection mode. You can select specific configuration files or all configuration files, then click **Delete** to remove them.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_azirevpn/azirevpn5.png" class="glboxshadow" alt="azirevpn delete" />

6.  Modify Authentication Information.

    Click the gear icon on the right and select **Modify Authentication Information** to edit your login credentials if necessary.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_azirevpn/azirevpn6.png" class="glboxshadow" alt="azirevpn edit credentials" />

7.  Log out.

    Click the gear icon on the right and select **Logout** to log out of your AzireVPN account.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_azirevpn/azirevpn7.png" class="glboxshadow" alt="azirevpn logout" />

## Set Up Hide.me<a href="#set-up-hideme" class="headerlink" title="Permanent link">¶</a>

<a href="https://hide.me/en/" target="_blank">Official Website</a>

In the web Admin Panel, go to **VPN** -\> **VPN Client Profile**. Select the **WireGuard** tab and click **Hide.me**.

1.  Enter your Hide.me **Username** and **Password** (i.e., the credentials you use to sign in to Hide.me), then click **Save and Continue**. It will generate configuration files for each server.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_hidemevpn/hideme1.png" class="glboxshadow" alt="hideme login" />

2.  Start a connection.

    Click the three-dot icon next to your preferred server and select **Start** to establish a connection.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_hidemevpn/hideme2-1.png" class="glboxshadow" alt="hideme start" />

    Once connected, a green dot will appear next to the configuration file.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_hidemevpn/hideme2-2.png" class="glboxshadow" alt="hideme connected" />

    You can also check the VPN connection details on the **VPN Dashboard**.

3.  Update servers.

    You can click **Update Servers** to obtain the latest available server list, avoiding connection failures caused by server maintenance or shutdown.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_hidemevpn/hideme3.png" class="glboxshadow" alt="hideme update servers" />

4.  Delete configurations.

    Click the gear icon on the right and select **Delete Configurations** to enter selection mode. You can select specific configuration files or all configuration files, then click **Delete** to remove them.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_hidemevpn/hideme4.png" class="glboxshadow" alt="hide.me delete" />

5.  Modify Authentication Information.

    Click the gear icon on the right and select **Modify Authentication Information** to edit your login credentials if necessary.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_hidemevpn/hideme5.png" class="glboxshadow" alt="hideme edit credentials" />

6.  Log out.

    Click the gear icon on the right and select **Logout** to log out of your Hide.me account.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_hidemevpn/hideme6.png" class="glboxshadow" alt="hide.me logout" />

## Set Up IPVanish<a href="#set-up-ipvanish" class="headerlink" title="Permanent link">¶</a>

<a href="https://affiliate.ipvanish.com/aff_c?offer_id=1&amp;aff_id=3073" target="_blank">Official Website</a>

In the web Admin Panel, go to **VPN** -\> **VPN Client Profile**. Select the **WireGuard** tab and click **IPVanish**.

1.  Enter your IPVanish **Username** and **Password** (i.e., the credentials you use to sign in to IPVanish), then click **Save and Continue**. It will generate configuration files for each server.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_ipvanish/ipvanish1.png" class="glboxshadow" alt="ipvanish login" />

2.  Select servers.

    Select the server(s) you want to connect to, and click **Apply**.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_ipvanish/ipvanish2.png" class="glboxshadow" alt="ipvanish select servers" />

3.  Start a connection.

    Click the three-dot icon next to your preferred server and select **Start** to establish a connection.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_ipvanish/ipvanish3-1.png" class="glboxshadow" alt="ipvanish start" />

    Once connected, a green dot will appear next to the configuration file.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_ipvanish/ipvanish3-2.png" class="glboxshadow" alt="ipvanish connected" />

    You can also check the VPN connection details on the **VPN Dashboard**.

4.  Update servers.

    You can click **Update Servers** to obtain the latest available server list, avoiding connection failures caused by server maintenance or shutdown.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_ipvanish/ipvanish4.png" class="glboxshadow" alt="ipvanish update servers" />

5.  Delete Configurations.

    Click the gear icon on the right and select **Delete Configurations** to enter selection mode. You can select specific configuration files or all configuration files, then click **Delete** to remove them.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_ipvanish/ipvanish5.png" class="glboxshadow" alt="ipvanish delete" />

6.  Modify Authentication Information.

    Click the gear icon on the right and select **Modify Authentication Information** to edit your login credentials if necessary.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_ipvanish/ipvanish6.png" class="glboxshadow" alt="ipvanish edit credentials" />

7.  Log out.

    Click the gear icon on the right and select **Logout** to log out of your IPVanish account.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_ipvanish/ipvanish7.png" class="glboxshadow" alt="ipvanish logout" />

## Set Up Mullvad<a href="#set-up-mullvad" class="headerlink" title="Permanent link">¶</a>

<a href="https://mullvad.net/" target="_blank">Mullvad</a> is a VPN service that helps keep your online activity, identity, and location private.

In the web Admin Panel, go to **VPN** -\> **VPN Client Profile**. Select the **WireGuard** tab and click **Mullvad**.

1.  Enter your Mullvad **Account** (16-digit number), then click **Save and Continue**. It will generate configuration files for each server.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_mullvad/mullvad1.png" class="glboxshadow" alt="mullvad login" />

2.  Select servers.

    Select the server(s) you want to connect to, and click **Apply**.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_mullvad/mullvad2.png" class="glboxshadow" alt="mullvad select server" />

3.  Start a connection.

    Click the three-dot icon next to your preferred server and select **Start** to establish a connection.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_mullvad/mullvad3-1.png" class="glboxshadow" alt="mullvad start" />

    Once connected, a green dot will appear next to the configuration file.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_mullvad/mullvad3-2.png" class="glboxshadow" alt="mullvad connected" />

    You can also check the VPN connection details on the **VPN Dashboard**.

4.  Update servers.

    You can click **Update Servers** to obtain the latest available server list, avoiding connection failures caused by server maintenance or shutdown.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_mullvad/mullvad4.png" class="glboxshadow" alt="mullvad update servers" />

5.  Go renew.

    If you click **Go Renew**, you will be directed to the official website to renew your subscription.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_mullvad/mullvad5.png" class="glboxshadow" alt="mullvad go renew" />

6.  Delete Configurations.

    Click the gear icon on the right and select **Delete Configurations** to enter selection mode. You can select specific configuration files or all configuration files, then click **Delete** to remove them.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_mullvad/mullvad6.png" class="glboxshadow" alt="mullvad delete" />

7.  Modify Authentication Information.

    Click the gear icon on the right and select **Modify Authentication Information** to edit your login credentials if necessary.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_mullvad/mullvad7.png" class="glboxshadow" alt="mullvad edit credentials" />

8.  Log out.

    Click the gear icon on the right and select **Logout** to log out of your Mullvad account.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_mullvad/mullvad8.png" class="glboxshadow" alt="mullvad logout" />

## Set Up NordVPN<a href="#set-up-nordvpn" class="headerlink" title="Permanent link">¶</a>

<a href="https://go.nordvpn.net/aff_c?offer_id=15&amp;aff_id=12016&amp;url_id=902" target="_blank">NordVPN</a> is an online VPN service that combines speed and security.

1.  Click <a href="https://my.nordaccount.com/" target="_blank">here</a> to log in to your NordVPN web account.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_nordvpn/nordvpn_login.png" class="glboxshadow" alt="nordvpn" />

    After logging in to the Nord dashboard, click **NordVPN** in the left menu, find the **Access Token** section, then click **Get Access token**.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_nordvpn/nord_token1.png" class="glboxshadow" alt="nordvpn token" />

    On the next page, click **Generate new token**.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_nordvpn/nord_token2.png" class="glboxshadow" alt="nordvpn token" />

    In the pop-up window, select token expiration date, then click **Generate token**.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_nordvpn/nord_token3.png" class="glboxshadow" alt="nordvpn token" />

    You will then get the access token, as shown below. Copy the token for later use.

    **Note**: The access token is only displayed once. Make sure you copy and use it now. After closing this window, the token will no longer be visible. If you fail to save it, you will need to generate a new one.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_nordvpn/nord_token4.png" class="glboxshadow" alt="nordvpn token" />

2.  Log in to the router's web Admin Panel, and go to **VPN** -\> **VPN Client Profile**. Select the **WireGuard** tab and click **NordVPN**.

    Enter **Token**, then click **Save and Continue**. It will generate configuration files for each server.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_nordvpn/nordvpn1.png" class="glboxshadow" alt="nordvpn login" />

3.  Select servers.

    Select the server(s) you want to connect to, and click **Apply**.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_nordvpn/nordvpn2.png" class="glboxshadow" alt="nordvpn select servers" />

4.  Start a connection.

    Click the three-dot icon next to your preferred server and select **Start** to establish a connection.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_nordvpn/nordvpn3-1.png" class="glboxshadow" alt="nordvpn start" />

    Once connected, a green dot will appear next to the configuration file.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_nordvpn/nordvpn3-2.png" class="glboxshadow" alt="nordvpn connected" />

    You can also check the VPN connection details on the **VPN Dashboard**.

5.  Update servers.

    You can click **Update Servers** to obtain the latest available server list, avoiding connection failures caused by server maintenance or shutdown.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_nordvpn/nordvpn4.png" class="glboxshadow" alt="nordvpn update servers" />

6.  Delete Configurations.

    Click the gear icon on the right and select **Delete Configurations** to enter selection mode. You can select specific configuration files or all configuration files, then click **Delete** to remove them.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_nordvpn/nordvpn5.png" class="glboxshadow" alt="nordvpn delete" />

7.  Modify Authentication Information.

    Click the gear icon on the right and select **Modify Authentication Information** to update your NordVPN token.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_nordvpn/nordvpn6.png" class="glboxshadow" alt="nordvpn edit credentials" />

8.  Log out.

    Click the gear icon on the right and select **Logout** to log out of your NordVPN account.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_nordvpn/nordvpn7.png" class="glboxshadow" alt="nordvpn logout" />

## Set Up PIA (Private Internet Access)<a href="#set-up-pia-private-internet-access" class="headerlink" title="Permanent link">¶</a>

<a href="https://privateinternetaccess.com/offer/GLiNET_71dx4t8bl" target="_blank">Official Website</a>

In the web Admin Panel, go to **VPN** -\> **VPN Client Profile**. Select the **WireGuard** tab and click **PIA**.

1.  Enter your PIA **Username** and **Password** (i.e., the credentials you use to sign in to PIA), then click **Save and Continue**. It will generate configuration files for each server.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_pia/pia1.png" class="glboxshadow" alt="pia login" />

2.  Select servers.

    Select the server(s) you want to connect to, and click **Apply**.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_pia/pia2.png" class="glboxshadow" alt="pia select servers" />

3.  Start a connection.

    Click the three-dot icon next to your preferred server and select **Start** to establish a connection.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_pia/pia3-1.png" class="glboxshadow" alt="pia start" />

    Once connected, a green dot will appear next to the configuration file.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_pia/pia3-2.png" class="glboxshadow" alt="pia connected" />

    You can also check the VPN connection details on the **VPN Dashboard**.

4.  Update servers.

    You can click **Update Servers** to obtain the latest available server list, avoiding connection failures caused by server maintenance or shutdown.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_pia/pia4.png" class="glboxshadow" alt="pia update servers" />

5.  Delete Configurations.

    Click the gear icon on the right and select **Delete Configurations** to enter selection mode. You can select specific configuration files or all configuration files, then click **Delete** to remove them.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_pia/pia5.png" class="glboxshadow" alt="pia delete" />

6.  Modify Authentication Information.

    Click the gear icon on the right and select **Modify Authentication Information** to edit your login credentials.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_pia/pia6.png" class="glboxshadow" alt="pia edit credential" />

7.  Log out.

    Click the gear icon on the right and select **Logout** to log out of your PIA account.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_pia/pia7.png" class="glboxshadow" alt="pia logout" />

## Set Up PureVPN<a href="#set-up-purevpn" class="headerlink" title="Permanent link">¶</a>

<a href="https://billing.purevpn.com/aff.php?aff=35535" target="_blank">Official Website</a>

<a href="https://purevpn.com/refer-a-friend-v2?referrer=bEZTci9KcmtQSTFPbXlPak03NWtENWZaL1BHNENlR0JOMzV6RURhWFhSOD0=" target="_blank">PureVPN 15-days free trial</a>

1.  Click <a href="https://www.purevpn.com/" target="_blank">here</a> to log in to your PureVPN dashboard.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_purevpn/purevpn_login.png" class="glboxshadow" alt="purevpn login" />

    After logging in, click **Subscriptions** in the left menu, scroll to the bottom to find your **credentials**. Copy the username and password for later use.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_purevpn/purevpn_credentials.png" class="glboxshadow" alt="purevpn credentials" />

2.  Log in to the router's web Admin Panel, and go to **VPN** -\> **VPN Client Profile**. Select the **WireGuard** tab and click **PureVPN**.

    Enter the copied **Username** and **Password**, then click **Save and Continue**.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_purevpn/purevpn1.png" class="glboxshadow" alt="purevpn login" />

    It will generate all available configuration files.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_purevpn/purevpn2.png" class="glboxshadow" alt="purevpn config files" />

3.  Start a connection.

    Click the three-dot icon next to your preferred server and select **Start** to establish a connection.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_purevpn/purevpn3-1.png" class="glboxshadow" alt="purevpn start" />

    Once connected, a green dot will appear next to the configuration file.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_purevpn/purevpn3-2.png" class="glboxshadow" alt="purevpn connected" />

    You can also check the VPN connection details on the **VPN Dashboard**.

4.  Update servers.

    You can click **Update Servers** to obtain the latest available server list, avoiding connection failures caused by server maintenance or shutdown.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_purevpn/purevpn4.png" class="glboxshadow" alt="purevpn update servers" />

5.  Delete Configurations.

    Click the gear icon on the right and select **Delete Configurations** to enter selection mode. You can select specific configuration files or all configuration files, then click **Delete** to remove them.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_purevpn/purevpn5.png" class="glboxshadow" alt="purevpn delete" />

6.  Modify Authentication Information.

    Click the gear icon on the right and select **Modify Authentication Information** to edit your login credentials.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_purevpn/purevpn6.png" class="glboxshadow" alt="purevpn edit credential" />

7.  Log out.

    Click the gear icon on the right and select **Logout** to log out of your PureVPN account.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_purevpn/purevpn7.png" class="glboxshadow" alt="purevpn logout" />

## Set Up Surfshark<a href="#set-up-surfshark" class="headerlink" title="Permanent link">¶</a>

<a href="https://get.surfshark.net/aff_c?offer_id=926&amp;aff_id=1400" target="_blank">Official Website</a>

In the web Admin Panel, go to **VPN** -\> **VPN Client Profile**. Select the **WireGuard** tab and click **Surfshark**.

1.  Enter your Surfshark **Username** and **Password** (i.e., the credentials you use to sign in to Surfshark), then click **Save and Continue**. It will generate configuration files for each server.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_surfshark/surfshark1.png" class="glboxshadow" alt="surfshark login" />

2.  Select servers.

    Select the server(s) you want to connect to, and click **Apply**.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_surfshark/surfshark2.png" class="glboxshadow" alt="surfshark select servers" />

3.  Start a connection.

    Click the three-dot icon next to your preferred server and select **Start** to establish a connection.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_surfshark/surfshark3-1.png" class="glboxshadow" alt="surfshark start" />

    Once connected, a green dot will appear next to the configuration file.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_surfshark/surfshark3-2.png" class="glboxshadow" alt="surfshark connected" />

    You can also check the VPN connection details on the **VPN Dashboard**.

4.  Update servers.

    You can click **Update Servers** to obtain the latest available server list, avoiding connection failures caused by server maintenance or shutdown.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_surfshark/surfshark4.png" class="glboxshadow" alt="surfshark update servers" />

5.  Refresh.

    You can click **Refresh** to update the public key if you cannot connect to the VPN server.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_surfshark/surfshark5.png" class="glboxshadow" alt="surfshark refresh" />

6.  Delete Configurations.

    Click the gear icon on the right and select **Delete Configurations** to enter selection mode. You can select specific configuration files or all configuration files, then click **Delete** to remove them.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_surfshark/surfshark6.png" class="glboxshadow" alt="surfshark delete" />

7.  Modify Authentication Information.

    Click the gear icon on the right and select **Modify Authentication Information** to edit your login credentials.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_surfshark/surfshark7.png" class="glboxshadow" alt="surfshark edit credential" />

8.  Log out.

    Click the gear icon on the right and select **Logout** to log out of your Surfshark account.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_surfshark/surfshark8.png" class="glboxshadow" alt="surfshark logout" />

## Set Up Windscribe<a href="#set-up-windscribe" class="headerlink" title="Permanent link">¶</a>

<a href="https://windscribe.com/yo/1u2h9ndl" target="_blank">Official Website</a>

In the web Admin Panel, go to **VPN** -\> **VPN Client Profile**. Select the **WireGuard** tab and click **Windscribe**.

1.  Enter your Windscribe **Username** and **Password** (i.e., the credentials you use to sign in to Windscribe), then click **Save and Continue**. It will generate configuration files for each server.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_windscribe/windscribe1.png" class="glboxshadow" alt="windscribe login" />

2.  Select servers.

    Select the server(s) you want to connect to, and click **Apply**.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_windscribe/windscribe2-1.png" class="glboxshadow" alt="windscribe select servers" />

    Then you will get a list of configuration files corresponding to the selected server.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_windscribe/windscribe2-2.png" class="glboxshadow" alt="windscribe config files" />

3.  Start a connection.

    Click the three-dot icon next to your preferred server and select **Start** to establish a connection.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_windscribe/windscribe3-1.png" class="glboxshadow" alt="windscribe start" />

    Once connected, a green dot will appear next to the configuration file.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_windscribe/windscribe3-2.png" class="glboxshadow" alt="windscribe connected" />

    You can also check the VPN connection details on the **VPN Dashboard**.

4.  Update servers.

    You can click **Update Servers** to obtain the latest available server list, avoiding connection failures caused by server maintenance or shutdown.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_windscribe/windscribe4.png" class="glboxshadow" alt="windscribe update servers" />

5.  Refresh.

    You can click **Refresh** to update the public key if you cannot connect to the VPN server.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_windscribe/windscribe5.png" class="glboxshadow" alt="windscribe refresh" />

6.  Delete Configurations.

    Click the gear icon on the right and select **Delete Configurations** to enter selection mode. You can select specific configuration files or all configuration files, then click **Delete** to remove them.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_windscribe/windscribe6.png" class="glboxshadow" alt="windscribe delete" />

7.  Modify Authentication Information.

    Click the gear icon on the right and select **Modify Authentication Information** to edit your login credentials.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_windscribe/windscribe7.png" class="glboxshadow" alt="windscribe edit credential" />

8.  Log out.

    Click the gear icon on the right and select **Logout** to log out of your Windscribe account.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_windscribe/windscribe8.png" class="glboxshadow" alt="windscribe logout" />

## Set Up X-VPN<a href="#set-up-x-vpn" class="headerlink" title="Permanent link">¶</a>

<a href="https://xvpn.io/" target="_blank">Official Website</a>

**Note**: X-VPN is integrated into GL.iNet routers starting from firmware v4.11.

1.  First, obtain X-VPN token on the official website.

    Click <a href="https://xvpn.io/login" target="_blank">here</a> to log in to your X-VPN web account.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_xvpn/xvpn1.png" class="glboxshadow" alt="xvpn login" />

    After logging in, click **Settings** in the left menu. Find **Login Token** and click **Generate**.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_xvpn/xvpn2.png" class="glboxshadow" alt="xvpn settings" />

    The page will generate a token that is valid for 15 minutes. Copy the token for later use.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_xvpn/xvpn3.png" class="glboxshadow" alt="xvpn generate token" />

2.  Log in to your GL.iNet router's web Admin Panel, and go to **VPN** -\> **VPN Client Profile**. Select the **WireGuard** tab and click **X-VPN**.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_xvpn/xvpn4.png" class="glboxshadow" alt="xvpn enter token" />

    Enter the token and click **Save and Continue**.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_xvpn/xvpn5.png" class="glboxshadow" alt="xvpn enter token" />

3.  Select the server(s) you want to connect to, and click **Apply**.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_xvpn/xvpn6.png" class="glboxshadow" alt="xvpn select servers" />

    Then you will get a list of configuration files corresponding to the selected server.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_xvpn/xvpn7.png" class="glboxshadow" alt="xvpn config files" />

4.  Start a connection.

    Click the three-dot icon next to your preferred server and select **Start** to establish a connection.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_xvpn/xvpn8.png" class="glboxshadow" alt="xvpn start" />

    Once connected, a green dot will appear next to the configuration file.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_xvpn/xvpn9.png" class="glboxshadow" alt="xvpn connected" />

    You can also check the VPN connection details, create and manage VPN tunnels and policies on the **VPN Dashboard**.

5.  Update servers.

    You can click **Update Servers** to obtain the latest available server list, avoiding connection failures caused by server maintenance or shutdown.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_xvpn/xvpn10.png" class="glboxshadow" alt="xvpn update servers" />

6.  Go renew.

    If you click **Go Renew**, you will be directed to the official website to renew your subscription.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_xvpn/xvpn11.png" class="glboxshadow" alt="xvpn renew" />

7.  Delete configurations.

    Click the gear icon on the right and select **Delete Configurations** to delete specific or all configuration files with one click.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_xvpn/xvpn12.png" class="glboxshadow" alt="xvpn delete" />

8.  Modify authentication information.

    Click the gear icon on the right and select **Modify Authentication Information** to edit your login token if necessary.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_xvpn/xvpn13.png" class="glboxshadow" alt="xvpn edit credential" />

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_xvpn/xvpn14.png" class="glboxshadow" width="600" alt="xvpn edit credential" />

9.  Log out.

    Click the gear icon on the right and select **Logout** to sign out if necessary. It will delete the account credential, associated public key, private key and configuration files stored on the router. Please proceed with caution.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_xvpn/xvpn15.png" class="glboxshadow" alt="xvpn logout" />

## Set Up WireGuard Client Manually (for other providers)<a href="#set-up-wireguard-client-manually-for-other-providers" class="headerlink" title="Permanent link">¶</a>

If you subscribe to other WireGuard service provider, download a configuration file from their website, then follow the steps below to set up the WireGuard Client. If you don't know how to download the configuration files, refer to [this guide](../../tutorials/how_to_get_configuration_files_from_wireguard_service_providers/) or contact their support.

In the web Admin Panel, go to **VPN** -\> **VPN Client Profile** and select the **WireGuard** tab in the upper right corner. On firmware v4.7 or v4.8, go to **VPN** -\> **WireGuard Client**.

1.  Click **Add Manually**.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_wireguard_client/add_manually.png" class="glboxshadow" alt="add manually" />

2.  It will create a group on the left sidebar.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_wireguard_client/create_a_group.png" class="glboxshadow" alt="add a new group" />

3.  Set a descriptive name for the group (e.g., azirevpn). Then upload a configuration file (supported formats: zip, tar, gz, conf, txt) or manually add configuration details (in text form).

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_wireguard_client/set_a_name.png" class="glboxshadow" alt="set the new group name" />

    1.  **Upload a configuration file**.

        Click on the upload area to upload your WireGuard configuration file, then click **Apply**.

        <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_wireguard_client/upload_configuration_file.png" class="glboxshadow" alt="upload profile" />

        <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_wireguard_client/upload_configuration_file_apply.png" class="glboxshadow" alt="after upload profile" />

    2.  **Manually add configuration**.

        Click on **Manually Add Configuration** at the bottom of the upload area.

        <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_wireguard_client/manually_add_configuration.png" class="glboxshadow" alt="add wireguard by text" />

        Set a descriptive name, and paste the configuration into the text box. Then click **Apply**.

        <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_wireguard_client/text_mode.png" class="glboxshadow" alt="add wireguard by text" /> <span class="small">(Text Mode)</span>

        If you want to verify each item, you can switch to the Item mode and check the config details. Then click **Apply**.

        <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_wireguard_client/item_mode.png" class="glboxshadow" alt="add wireguard by item mode" /> <span class="small">(Item Mode)</span>

4.  Click the three-dot icon on the right side to start the connection.

    <img src="https://static.gl-inet.com/docs/router/en/4/interface_guide/wireguard_client/set_up_wireguard_client/start_edit_delete.png" class="glboxshadow" alt="start the profile" />

    Once connected, a green dot will appear next to the configuration file.

    You can also check the VPN connection details on the **VPN Dashboard**.

## Set Up WireGuard Client via Mobile App<a href="#set-up-wireguard-client-via-mobile-app" class="headerlink" title="Permanent link">¶</a>

You can also set up a WireGuard client via the [mobile app](https://www.gl-inet.com/app/#download-app-glinet).

The mobile app integrates some WireGuard service providers, such as AzireVPN, Mullvad VPN, OVPN, StrongVPN, and PIA VPN. You can easily set up a WireGuard client by entering the login credentials of the WireGuard service you subscribed to.

Install the app and follow the on-screen instructions to set up as needed.

## Set Up WireGuard Server on GL.iNet Router<a href="#set-up-wireguard-server-on-glinet-router" class="headerlink" title="Permanent link">¶</a>

Do not want to subscribe to third-party VPN services? You may purchase two GL.iNet routers – set one as WireGuard server and the other as WireGuard client.

This is especially suitable for scenarios where your home network's ISP provides a Public IP, and you want to connect to your home network via VPN when away from home to ensure security and access to internal network resources. This eliminates the cost and hassle of continuously subscribing to commercial VPN services.

For WireGuard server setup, please check [here](../wireguard_server/).

------------------------------------------------------------------------

WireGuard® is a registered trademark of Jason A.Donenfeld.

------------------------------------------------------------------------

Still have questions? Visit our <a href="https://forum.gl-inet.com" target="_blank">Community Forum</a> or <a href="https://www.gl-inet.com/contacts/" target="_blank">Contact us</a>.

Was this page helpful?


Thanks for your feedback!


Thanks for your feedback! Help us improve this page by <a href="https://glinet.feishu.cn/share/base/form/shrcnbojSI6bg5XpcptdEzhQjpc" data-prefill="Which page needs improvement?" target="_blank" rel="noopener">telling us what you're missing</a>.


Back to top

