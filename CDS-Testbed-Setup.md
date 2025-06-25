# Testbed Instructions

These are instructions for setup of the VM for the CDS Demo.

TODO: (check on this) It may be required that the host machine have a TPM

## Steps

1. First create a fresh VM with Fedora 41 server installed

   - Ensure during the VM setup that EFI is enabled
   - Create a user `demo` with password `password` that has sudo permissions

1. Install some needed packages

   - System Deps: `sudo dnf install tmux git cmake gcc openssl-devel tpm2-tss-devel tpm2-tools opam selinux-policy-devel`
     - `openssl-devel tpm2-tss-devel tpm2-tools` needed for `asp-libs` asps
     - `opam selinux-policy-devel` needed for `demo_layered_attestation` building of Ocaml code and SELinux policy
     - `tmux` needed for `am-cakeml` demo scripts
     - Others are just generally needed
   - Rust: `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`
     Standard/default install option (1) is sufficient.
     Make sure to `source ~/.cargo/env` after install so rust binaries are available.
   - CakeML:

   ```bash
   wget https://github.com/CakeML/cakeml/releases/download/v2747/cake-x64-64.tar.gz
   tar -xvf cake-x64-64.tar.gz
   cd cake-x64-64
   make
   sudo cp cake /usr/local/bin/cake
   ```

1. `opam` setup:

   - After opam is first installed, run `opam init`. You can choose the default configuration (1).
   - Then source `~/.bashrc`
   - Install the following packages via `opam install dune yojson`

1. Clone necessary demo repositories (Note, all command should be run from `~`)

   - `git clone https://github.com/ku-sldg/asp-libs.git`
   - `git clone https://github.com/ku-sldg/demo_layered_attestation.git`
   - `git clone https://github.com/ku-sldg/am-cakeml.git`

1. Build `asp-libs`

   ```bash
   # nav to directory
   cd ~/asp-libs
   # make all asp binaries (into 'target/release')
   make all
   # change permissions on necessary asps
   sudo ./supporting_scripts/change_perms.sh
   ```

1. Build `demo_layered_attestation`

   1. Build the `CDS_DEMO`
      ```bash
      # nav to directory
      cd ~/demo_layered_attestation/email_header_filtering_demo
      # setup some variables
      export DEMO_ROOT=/home/demo/demo_layered_attestation
      export CDS_BIN=$DEMO_ROOT/installed_dir/bin/
      # make a bin
      mkdir $CDS_BIN
      # build project
      dune build @install
      # install files
      dune install --bin $CDS_BIN
      ```
      - To run the CDS servers, execute `$CDS_BIN/orchestrate`
      - To run example emails through the servers, run `$CDS_BIN/deliver_to_cds`
   2. Build the SELinux Policy:
      ```bash
      # nav to dir
      cd /home/demo/demo_layered_attestation/selinux_policy
      # compile the selinux policy
      make -f /usr/share/selinux/devel/Makefile
      # this ^ should have created `demo_pipeline.pp` file
      # install the policy
      sudo semodule -i demo_pipeline.pp
      ```
      Note: check `sestatus` to ensure that `SELinux status: enabled` and `Current mode: enforcing` are set

1. Poweroff and Setup the TPM

   - Right click on the Virtual Machine in VirtualBox and select "Settings"
   - Go to "System" in sidebar and set the "TPM" dropdown to "v2.0"
   - Power the VM back on and login
   - Ensure that `/dev/tpmrm0` exists
   - Ensure that `sudo tpm2_pcrread` gives an output
   - ```bash
     mkdir /home/demo/am_tpm_dir
     # set var needed by supporting tpm scripts and TPM ASPs
     export AM_TPM_DIR=/home/demo/am_tpm_dir
     export TCTI=device:/dev/tpmrm0
     # generate policies and keys
     sudo -E /home/demo/asp-libs/supporting_scripts/gen_policies.sh
     sudo -E /home/demo/asp-libs/supporting_scripts/gen_keys.sh
     # Note: read the readme in supporting_scripts folder for help with TPM stuff
     # setup the permissions on TPM asps so they can access TPM keys, etc.
     sudo /home/demo/asp-libs/supporting_scripts/change_perms.sh
     ```

1. Secure boot must be enabled

1. Every IMA policy must be signed by a CA-trusted key. A CA key can be put in Machine Owner Keys (MOK). Then a second key that has a certificate from the CA can be used to sign a custom IMA policy. For our purposes we will create our own CA (in most instances this will be required). Alternatively, it might be possible to recompile the kernel with custom keys. Create IMA CA and signing key according to [link](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_monitoring_and_updating_the_kernel/enhancing-security-with-the-kernel-integrity-subsystem_managing-monitoring-and-updating-the-kernel#creating-custom-ima-keys-using-openssl_enhancing-security-with-the-kernel-integrity-subsystem).

1. Import key into MOK (Machine Owner Keys)

   - ensure secure boot is enabled with `mokutil --sb-state`
   - import the IMA CA to MOK: `sudo mokutil --import custom_ima_ca.der`
   - This will ask you for a password to input to enter the key, this is unimportant, just use `password` or something else simple
   - This will make this custom IMA CA a "trusted" key under the `.machine` keyring (Eric Snowberg's patch merged in Linux 6.4)
   - Reboot the machine, and press any key to open MOK management
     - Enroll MOK > Continue > Yes > Enter password, then reboot
   - The IMA CA key should now appear after `sudo keyctl list %:.machine`

1. `sudo dnf install ima-evm-utils`

1. Now we will create our custom IMA policy in `/etc/sysconfig/ima-policy`

   ```
   # Some lines are intended to be commented out in this file.
   # Some may be good to enable later, such as the SELinux context types at the
   # beginning, which will prevent the policy from loading when SELinux is not
   # enabled.
   # Others because they are included in a built-in policy that has some good
   # defaults, but specific options  that make a system difficult to use as a
   # general-purpose system. Specifically, uncommenting them without investigating
   # may leave a system unbootable without enabling fix mod or generating tons of
   # logs. I've included them for clarity in case anyone is reading this file
   # and wondering what the built-in policies do without trying to dig through IMA
   # documentation.
   ###############################################################################
   # The following lines are for SELinux
   #dont_measure obj_type=auth_cache_t
   #dont_appraise obj_type=auth_cache_t
   #dont_measure obj_type=cron_log_t
   #dont_appraise obj_type=cron_log_t
   #dont_measure obj_type=dirmngr_log_t
   #dont_appraise obj_type=dirmngr_log_t
   #dont_measure obj_type=dracut_var_log_t
   #dont_appraise obj_type=dracut_var_log_t
   #dont_measure obj_type=faillog_t
   #dont_appraise obj_type=faillog_t
   #dont_measure obj_type=fsadm_log_t
   #dont_appraise obj_type=fsadm_log_t
   #dont_measure obj_type=getty_log_t
   #dont_appraise obj_type=getty_log_t
   #dont_measure obj_type=initrc_var_log_t
   #dont_appraise obj_type=initrc_var_log_t
   #dont_measure obj_type=lastlog_t
   #dont_appraise obj_type=lastlog_t
   #dont_measure obj_type=nscd_log_t
   #dont_appraise obj_type=nscd_log_t
   #dont_measure obj_type=portage_log_t
   #dont_appraise obj_type=portage_log_t
   #dont_measure obj_type=rsync_log_t
   #dont_appraise obj_type=rsync_log_t
   #dont_measure obj_type=user_cron_spool_log_t
   #dont_appraise obj_type=user_cron_spool_log_t
   #dont_measure obj_type=var_log_t
   #dont_appraise obj_type=var_log_t
   #dont_measure obj_type=wtmp_t
   #dont_appraise obj_type=wtmp_t
   ###############################################################################
   # The following lines are from built-in tcb policy
   # PROC_SUPER_MAGIC = 0x9fa0
   dont_measure fsmagic=0x9fa0
   # SYSFS_MAGIC = 0x62656572
   dont_measure fsmagic=0x62656572
   # DEBUGFS_MAGIC = 0x64626720
   dont_measure fsmagic=0x64626720
   # TMPFS_MAGIC = 0x01021994
   dont_measure fsmagic=0x1021994
   # DEVPTS_SUPER_MAGIC=0x1cd1
   dont_measure fsmagic=0x1cd1
   # BINFMTFS_MAGIC=0x42494e4d
   dont_measure fsmagic=0x42494e4d
   # SECURITYFS_MAGIC=0x73636673
   dont_measure fsmagic=0x73636673
   # SELINUX_MAGIC=0xf97cff8c
   dont_measure fsmagic=0xf97cff8c
   # SMACK_MAGIC=0x43415d53
   dont_measure fsmagic=0x43415d53
   # CGROUP_SUPER_MAGIC=0x27e0eb
   dont_measure fsmagic=0x27e0eb
   # CGROUP2_SUPER_MAGIC=0x63677270
   dont_measure fsmagic=0x63677270
   # NSFS_MAGIC=0x6e736673
   dont_measure fsmagic=0x6e736673
   #measure func=MMAP_CHECK mask=MAY_EXEC
   #measure func=BPRM_CHECK mask=MAY_EXEC
   #measure func=FILE_CHECK mask=MAY_READ uid=0
   #measure func=MODULE_CHECK
   #measure func=FIRMWARE_CHECK
   ###############################################################################
   # The following lines are from built-in tcb_appraise policy
   # PROC_SUPER_MAGIC = 0x9fa0
   dont_appraise fsmagic=0x9fa0
   # SYSFS_MAGIC = 0x62656572
   dont_appraise fsmagic=0x62656572
   # DEBUGFS_MAGIC = 0x64626720
   dont_appraise fsmagic=0x64626720
   # TMPFS_MAGIC = 0x01021994
   dont_appraise fsmagic=0x1021994
   # RAMFS_MAGIC
   dont_appraise fsmagic=0x858458f6
   # DEVPTS_SUPER_MAGIC=0x1cd1
   dont_appraise fsmagic=0x1cd1
   # BINFMTFS_MAGIC=0x42494e4d
   dont_appraise fsmagic=0x42494e4d
   # SECURITYFS_MAGIC=0x73636673
   dont_appraise fsmagic=0x73636673
   # SELINUX_MAGIC=0xf97cff8c
   dont_appraise fsmagic=0xf97cff8c
   # SMACK_MAGIC=0x43415d53
   dont_appraise fsmagic=0x43415d53
   # NSFS_MAGIC=0x6e736673
   dont_appraise fsmagic=0x6e736673
   # CGROUP_SUPER_MAGIC=0x27e0eb
   dont_appraise fsmagic=0x27e0eb
   # CGROUP2_SUPER_MAGIC=0x63677270
   dont_appraise fsmagic=0x63677270
   #appraise fowner=0
   ###############################################################################
   # following lines are custom
   measure func=BPRM_CHECK mask=MAY_EXEC fowner=1000
   appraise func=BPRM_CHECK mask=MAY_EXEC fowner=1000 appraise_type=imasig
   ```

   and sign it with `sudo evmctl ima_sign /etc/sysconfig/ima-policy -k custom_ima.priv`

1. Enable IMA in fix mode with `grubby --update-kernel=/boot/vmlinuz-$(uname -r) --args="ima_policy=appraise_tcb ima_appraise=fix"`

1. Create `/etc/dracut.conf.d/98-integrity.conf` and in that file put
   `add_dracutmodules+=" integrity "`, then do `sudo  dracut -f`

1. Copy custom IMA signing key to directory that integrity dracut module loads from:
   `sudo cp ima.der /etc/keys/ima/`

1. Reboot and disable secure boot (IMA fix mode only works if secure boot is off)

   - The output of `sudo cat /sys/kernel/security/ima/policy` should match the custom IMA policy

1. At this point, IMA is booted in fix mode with a custom policy. Now the appropriate files need to be opened and hashed by IMA (or signed by an admin).

   - For our policy, we are only checking files that get opened for execution that are owned by uid 1000 (the demo user).

     - To make sure the default `appraise_tcb` policy is satisifed (even though this may not be necessary since it is only used early in boot), do `sudo find / -fstype xfs -type f -uid 0 -exec evmctl ima_hash '{}' \;`
     - ~~**For hashing files**, the following command will find all executables recursively from the current directory (home in our case) owned by the demo user and add IMA hashes:
       `sudo find . -xdev -type f -executable -uid 1000 -exec evmctl ima_hash '{}' \;`. Note: This is sufficient for our policy, but not for others.~~
<!-- TODO: replace `evmctl ima_hash` with `evmctl sign --imasig` probably -->

       Using hashing is **not** permitted by our policy, but for certain policies would be viable.
       We do not allow hashing, because our policy allows reading files, but not executing them. However, if the file changes then it can be re-read (and thus re-hashed) which would defeat the protections we want IMA to enforce.

     - **For signing files**, the following command will sign all the executables: `sudo find . -xdev -type f -executable -uid 1000 -exec evmctl ima_sign '{}' -k custom_ima.priv \;`. Signing is a sufficient alternative to hashing. It is also possible to set up IMA such that signatures are required and hashes will not allow access. Note: In reality, the `custom_ima.priv` file should NOT be available on the machine at runtime, and should be stored offline. An administrator would thus need to provide a signature of a file and it would need to be manually updated, but we will not go into the detail for that here.

   - For other policies, other strategies may be needed to get files hashed/signed. One basic but often incomplete strategy is to simply allow the system to run in fix mode for an extended period of time under normal usecases. Complete strategies probably involve create a find command with sufficient arguments to find all the files that need to be hashed.
   - Other details on policy configuration can be found at the [Gentoo Wiki 1](https://wiki.gentoo.org/wiki/Integrity_Measurement_Architecture), [2](https://wiki.gentoo.org/wiki/Integrity_Measurement_Architecture/Recipes) and the [IMA Read the Docs](https://ima-doc.readthedocs.io/en/latest/policy-syntax.html).

1. Enable IMA in fix mode with `grubby --update-kernel=/boot/vmlinuz-$(uname -r) --remove-args="ima_appraise=enforce" --args="ima_appraise=enforce"`

1. Reboot the system with secure boot re-enabled

   - The output of `sudo cat /sys/kernel/security/ima/policy` should match the custom IMA policy

1. Congratulations! You are one of the only people in the world to follow the correct steps to enable a custom IMA policy!

1. Warning: Something interesting about this policy is because we only care about appraising files when they are opened for execution, that means a user can read them and re-sign them at runtime without rebooting the machine into IMA fix mode. This is why in a real system, the key would need be held off-machine, and an administrator could provide an updated signature that the user could attach to the new binary. In a policy where files get rejected for read, fixing them with this method becomes much more difficult, and it is probably more practical to reboot the system in IMA fix mode.

1. Set some stuff: (or put it in you `~/.bashrc`)

   ```bash
   export AM_TPM_DIR=/home/demo/am_tpm_dir/
   export ASP_BIN=/home/demo/asp-libs/target/release
   export AM_ROOT=/home/demo/am-cakeml
   export DEMO_ROOT=/home/demo/demo_layered_attestation/
   export TCTI=device:/dev/tpmrm0
   ```

1. Build and Setup AM:

   ```bash
   # build am
   cd ~/am-cakeml/tests
   make ci_build
   # generate golden values files from your system
   openssl dgst -sha256 -binary $DEMO_ROOT/installed_dir/bin/rewrite_one > $AM_ROOT/tests/DemoFiles/goldenFiles/rewrite_one
   openssl dgst -sha256 -binary $DEMO_ROOT/installed_dir/bin/filter_one > $AM_ROOT/tests/DemoFiles/goldenFiles/filter_one
   # selinux golden values
   sudo semodule --cil --extract=demo_pipeline
   openssl dgst -sha256 -binary ./demo_pipeline.cil > $AM_ROOT/tests/DemoFiles/goldenFiles/demo_pipeline_golden.cil
   ```

1. Run a demo successfully:
   `/home/demo/am-cakeml/tests/CI/Test.sh -t cds_tpm -h`

1. Verify all the stuff is set as you expect:

   ```bash
   mokutil --sb-state # expect: "SecureBoot enabled"
   sudo keyctl list %:.machine
   # Expect something like:
   # """
   # 1 key in keyring:
   # 407736656: ---lswrv     0     0 asymmetric: YOUR_ORG: YOUR_COMMON_NAME IMA CA: 35564eb0555eaf6d6d00053de45e3578b1068adc
   # """
   sudo cat /sys/kernel/security/ima/policy
   # Expect this to be the same as the policy set in previous steps, just with comments removed
   ```

1. **Note:** If you made it this far, you are nerd.