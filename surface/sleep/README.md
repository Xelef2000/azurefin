# Controlled RTC wake experiment

Build from the immutable signed v0.0.37-alpha base image. Replace only
kernel-azurefin 2.0.3 with experimental 2.0.11 from the isolated
rtc-wake-test COPR repository. The build fails if another RPM changes and
regenerates the matching initramfs and devicetree.

Kernel build: https://copr.fedorainfracloud.org/coprs/build/11406252

The driver and probe cleanup are experimental; alarm delivery, suspend
wake and failure paths have not been validated on this hardware. Preserve
v37 and v34 rollback deployments and coordinate encrypted-root unlock for
reboot. Test RTC identification by name, awake alarm delivery, then a short
attended suspend with a manual wake fallback. Do not assume rtc0 is the new
RTC or change the existing clock setup. Do not promote the testing channel.
