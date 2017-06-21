`var network = new WlanAvailableNetwork();
            network.dot11BssType = Dot11BssType.Infrastructure;
            network.Dot11PhyTypes = new[] { Dot11PhyType.Any };

            network.dot11Ssid = new Dot11Ssid
            {
                SSID = Encoding.ASCII.GetBytes(item.SSID),
                SSIDLength = (uint)item.SSID.Length
            };

            network.dot11DefaultAuthAlgorithm = Dot11AuthAlgorithm.RSNA_PSK;
            network.dot11DefaultCipherAlgorithm = Dot11CipherAlgorithm.CCMP;
            network.securityEnabled = true;
            network.networkConnectable = true;
            AccessPoint ap = new AccessPoint(new WlanClient().Interfaces.FirstOrDefault(), network, true);
            network.profileName = item.SSID;
            var authrequest = new AuthRequest(ap) { Password = item.Key };
            bool connected = ap.Connect(authrequest, true);`
