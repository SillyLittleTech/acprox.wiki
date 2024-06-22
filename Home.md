# ACPROX
ACPROX is a user friendly proxy solution.

## Usage
### Apps
The apps section of the Ui allows you to use premade apps (and add your own) to quickly access proxied content.
### Browse
The browse feature allows you to search Google (via proxy) or manually enter a destination URL.
### Settings
In the settings page you can set up
- Tab cloaking (To apply camo to the tab) 
- Panic buttons (To quickly go to a specified URL when a key combo is pressed)
- Themes (Cosmetic changes to website) 
## Technical Details
### URL Encoding 
URLs are encoded using a XOR cypher to prevent easy network recognition. \
URLs are then served on the [`/service/`](https://go.sillylittle.tech/service/) path, with the server residing on [`/bare/`](https://go.sillylittle.tech/bare/) and components on [`/uv/`](https://go.sillylittle.tech/uv/)
### OSS Used
https://github.com/titaniumnetwork-dev/Ultraviolet \
https://github.com/tomphttp/bare-server-node \
https://github.com/liriliri/eruda