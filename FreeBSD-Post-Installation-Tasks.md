1. Update FreeBSD via freebsd-update:

 NOTE for FreeBSD 10.0: Update /etc/freebsd-update.conf before updating! Change 'world' to 'world/base' to exclude 'lib32'. This was a bug in freebsd-update when 10.1 was released.

     `# freebsd-update fetch`


 	# freebsd-update fetch
 	# freebsd-update install

 Reboot and re-run freebsd-update install (if prompted).

2. Create /etc/auth.conf (empty file) or else DirectAdmin will complain and not let you login to the control panel with the admin account.

	`# touch /etc/auth.conf`

3. Prevent installation of X11 libraries/binaries by modifying /etc/make.conf with:

	`WITHOUT="X11"`

4. Fetch the Ports database (on new installs).

	`# portsnap fetch extract`

 Or update an existing Ports database:

	`# portsnap fetch update`

5. Install and update pkg to the latest version. Simply type:

	`# pkg`

 The system will then bootstrap the latest version of pkg for you.

6. Install Perl 5.18:

	`# pkg install lang/perl5.18`

7. Optional: Install FreeBSD compatibility binaries (required for Vmware Tools installation):

	`# pkg install misc/compat6x misc/compat7x misc/compat8x misc/compat9x`

8. Optional: Install VMware Tools.

9. Install portmaster:

 via ports (defaults OK):

	`# cd /usr/ports/ports-mgmt/portmaster && make install clean`

 or via binary install:

	`# pkg install ports-mgmt/portmaster`

10. Install DirectAdmin: (move this step)

	`# wget setup.sh`

	`# ./setup.sh <client_id> <license_id> server01.example.com vmx0`

(move these steps)
11. Install additional services.
12. Apply necessary tweaks.
13. Apply basic system security.
14. ???
15. Profit.