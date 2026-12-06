# RTC relative alarm test image

Build from immutable signed v0.0.37-alpha, replacing only kernel-azurefin
2.0.3 with experimental 2.0.14. The build verifies the remaining RPMs,
regenerates initramfs and devicetree, and audits the resulting image.

Kernel build: https://copr.fedorainfracloud.org/coprs/build/11436684

The RTC compatibility mode is disabled by default. Loading rtc_qcom_glink
with legacy_alarm=1 enables the experimental relative-alarm interface. It
uses the system clock for wall time and does not write the hardware clock.
Timer setting, cancellation, alarm delivery and suspend wake have not been
validated on the device. Test awake first, preserve v37/v34 rollbacks, and
coordinate LUKS unlock before reboot. Do not promote the testing channel.
