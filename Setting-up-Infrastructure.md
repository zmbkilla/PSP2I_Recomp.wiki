# PSP2i Online Server Setup

## Overview

We'll be using my server for now to allow testing of **PSP2i Recomp online functionality**.

## Configuration

To connect to the server, edit `psp2i_online.ini` and change the following settings:

```ini
rpcn_host=bl00d3dg3.xyz
sega_server_redirect=game.revurb.us
sega_server_scheme=
sega_server_ignore_cert=1
```

Save the file after making these changes.

## Important Notes

- Full functionality and support are not guaranteed.
- The server may be unavailable or reset at any time.
- Please report any issues encountered during testing.
- **Remember your login username!** Your RPCN login username is tied to your player ID on the SEGA server. Keep it consistent and avoid changing it, as it may affect your player identity in-game.

## Future Plans

The long-term goal is to support multiple RPCN servers while maintaining a **single shared SEGA server** for PSP2i Recomp. This would allow players to use different RPCN instances while connecting to the same SEGA server for online functionality.
