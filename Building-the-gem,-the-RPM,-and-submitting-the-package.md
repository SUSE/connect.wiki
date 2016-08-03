When it's time to release a new gem/RPM, these are the steps to follow.

## Requirements

- **gem2rpm**: You must have gem2rpm installed from https://build.opensuse.org/package/show/devel:languages:ruby/rubygem-gem2rpm. This version of gem2rpm is necessary because it has a patch to accept a `--config` parameter.

- **osc**: a Subversion-like command-line tool to interact with the openSUSE Build Service. Install with: `sudo zypper in osc`

## Building

To release a new version, first bump the version of the library, then re-build the packages:

```
$ cd CONNECT_DIR
$ bundle exec bump patch # This will create a new commit bumping the version
$ vi package/SUSEConnect.spec # Manually bump the version here as well
$ rake build
```

You should see a lot of output, which will end with two lines pointing to the built RPMs, like:

```
/var/tmp/build-root/SLE_12-x86_64/home/abuild/rpmbuild/RPMS/x86_64/ruby2.1-rubygem-suse-connect-0.2.24-0.x86_64.rpm
/var/tmp/build-root/SLE_12-x86_64/home/abuild/rpmbuild/RPMS/x86_64/SUSEConnect-0.2.24-0.x86_64.rpm
```

Then, to see your changes:

```
$ cd package
$ osc status
?    SUSEConnect.5.ronn
?    SUSEConnect.8.ronn
?    sles12.spec.erb
M    SUSEConnect.5.gz
M    SUSEConnect.8.gz
M    SUSEConnect.spec
M    suse-connect-0.2.24.gem
```

As you can see, the package has been modified (`M`).

You should also add a new entry to the CHANGELOG, mentioning any Bugzilla issues (with `bnc#BUGNUMBER`) that were fixed and Fate entries (with `fate#FATENUMBER`) completed, with:

```
$ osc vc
```

If you check the status again, you should see that `SUSEConnect.changes` has been modified:

```
$ osc status
?    SUSEConnect.5.ronn
?    SUSEConnect.8.ronn
?    sles12.spec.erb
M    SUSEConnect.5.gz
M    SUSEConnect.8.gz
M    SUSEConnect.changes
M    SUSEConnect.spec
M    suse-connect-0.2.24.gem
```

Now, commit your changes:

```
$ osc commit
```

A new revision will be committed and you should be able to see it in https://build.suse.de/package/revisions/Devel:SCC:suseconnect/SUSEConnect

## Submitting

### To an Unreleased SLES Version

To submit the package to a SLES version which has **not** been released yet (ie. it has not reached GM), you can use the "Submit package" link in the [OBS project page](https://build.suse.de/package/show/Devel:SCC:suseconnect/SUSEConnect). Fill out the form with something like:

> To target project: SUSE:SLE-12-SP1:GA (modify this entry accordingly)<br>
> To target package: SUSEConnect

### To a Released SLES Version

To submit the package to a **released** SLES version, you must create a maintenance request using the following command:

```
osc mr Devel:SCC:suseconnect SUSEConnect SUSE:SLE-12:Update --no-cleanup
```