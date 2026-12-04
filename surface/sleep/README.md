# RTC firmware diagnostic image

Build from the immutable signed v0.0.37-alpha base image. Replace only
kernel-azurefin 2.0.3 with experimental 2.0.12 from the isolated
rtc-wake-test COPR repository. The build checks that all other RPMs are
unchanged and regenerates the matching initramfs and devicetree.

Kernel build: https://copr.fedorainfracloud.org/coprs/build/11434669

The kernel adds an opt-in read-only timer query to the experimental RTC
GLINK driver. Normal probe behavior is unchanged. Loading the module with
`diagnostic_timer=0` or `diagnostic_timer=1` queries one firmware timer and
leaves the RTC driver unbound; it does not set the clock or arm an alarm.
This is an investigation tool, not a verified wake fix. Preserve the v37 and
v34 rollback deployments and coordinate the reboot for encrypted-root unlock.
Do not promote the testing channel.
