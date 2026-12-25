# Changelog

## [2.8.2](https://github.com/dev-sec/ssh-baseline/tree/2.8.2) (2026-12-25)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.8.1...2.8.2)

**Merged pull requests:**

- Expect mlkem768x25519-sha256 first in the kex list for OpenSSH 9.9+ [\#221](https://github.com/dev-sec/ssh-baseline/pull/221) ([Danielshd](https://github.com/Danielshd))

## [2.8.1](https://github.com/dev-sec/ssh-baseline/tree/2.8.1) (2024-08-21)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.8.0...2.8.1)

**Implemented enhancements:**

- use centralised issue templates and workflows [\#210](https://github.com/dev-sec/ssh-baseline/pull/210) ([schurzi](https://github.com/schurzi))

**Closed issues:**

- Update detection of applicable ciphers/kex/mac to use OpenSSH version instead of OS version [\#205](https://github.com/dev-sec/ssh-baseline/issues/205)

**Merged pull requests:**

- ensure compatibility with new inspec version [\#215](https://github.com/dev-sec/ssh-baseline/pull/215) ([schurzi](https://github.com/schurzi))
- add spellchecking with codespell [\#214](https://github.com/dev-sec/ssh-baseline/pull/214) ([schurzi](https://github.com/schurzi))
- Configure Renovate [\#213](https://github.com/dev-sec/ssh-baseline/pull/213) ([renovate[bot]](https://github.com/apps/renovate))
- extend BSD Support [\#212](https://github.com/dev-sec/ssh-baseline/pull/212) ([schurzi](https://github.com/schurzi))
- simplify crypto library [\#209](https://github.com/dev-sec/ssh-baseline/pull/209) ([rndmh3ro](https://github.com/rndmh3ro))

## [2.8.0](https://github.com/dev-sec/ssh-baseline/tree/2.8.0) (2022-09-29)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.7.0...2.8.0)

**Implemented enhancements:**

- add support for EL9 [\#207](https://github.com/dev-sec/ssh-baseline/pull/207) ([rndmh3ro](https://github.com/rndmh3ro))
- add basic support for Ubuntu 22 [\#204](https://github.com/dev-sec/ssh-baseline/pull/204) ([schurzi](https://github.com/schurzi))

**Merged pull requests:**

- fix detection for centos stream [\#208](https://github.com/dev-sec/ssh-baseline/pull/208) ([rndmh3ro](https://github.com/rndmh3ro))
- add more support for debian 11 [\#206](https://github.com/dev-sec/ssh-baseline/pull/206) ([rndmh3ro](https://github.com/rndmh3ro))
- Change linting to Cookstyle [\#203](https://github.com/dev-sec/ssh-baseline/pull/203) ([schurzi](https://github.com/schurzi))

## [2.7.0](https://github.com/dev-sec/ssh-baseline/tree/2.7.0) (2022-01-12)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.6.3...2.7.0)

**Implemented enhancements:**

- Add support for AlmaLinux [\#199](https://github.com/dev-sec/ssh-baseline/pull/199) ([rickhlx](https://github.com/rickhlx))
- update code to conform to new linting rules [\#190](https://github.com/dev-sec/ssh-baseline/pull/190) ([schurzi](https://github.com/schurzi))

**Closed issues:**

- Add support for AlmaLinux [\#200](https://github.com/dev-sec/ssh-baseline/issues/200)

**Merged pull requests:**

- use input instead of attribute [\#201](https://github.com/dev-sec/ssh-baseline/pull/201) ([micheelengronne](https://github.com/micheelengronne))
- add support for Rocky Linux [\#198](https://github.com/dev-sec/ssh-baseline/pull/198) ([schurzi](https://github.com/schurzi))
- fix rubocop error for Rakefile [\#195](https://github.com/dev-sec/ssh-baseline/pull/195) ([schurzi](https://github.com/schurzi))
- add dependency to chef-config for CI [\#194](https://github.com/dev-sec/ssh-baseline/pull/194) ([schurzi](https://github.com/schurzi))
- Added OpenSSH 8.5/8.5p1 KexAlgorithms Support [\#192](https://github.com/dev-sec/ssh-baseline/pull/192) ([lonkey](https://github.com/lonkey))
- use version tag for changelog action [\#191](https://github.com/dev-sec/ssh-baseline/pull/191) ([schurzi](https://github.com/schurzi))
- GitHub action [\#189](https://github.com/dev-sec/ssh-baseline/pull/189) ([rndmh3ro](https://github.com/rndmh3ro))

## [2.6.3](https://github.com/dev-sec/ssh-baseline/tree/2.6.3) (2021-01-20)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.6.2...2.6.3)

**Merged pull requests:**

- add control for small RSA HostKey [\#188](https://github.com/dev-sec/ssh-baseline/pull/188) ([schurzi](https://github.com/schurzi))
- Change "Disable IgnoreRhosts" to "Enable IgnoreRhosts" [\#187](https://github.com/dev-sec/ssh-baseline/pull/187) ([JosephDillon](https://github.com/JosephDillon))

## [2.6.2](https://github.com/dev-sec/ssh-baseline/tree/2.6.2) (2021-01-12)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.6.1...2.6.2)

**Implemented enhancements:**

- reduce max startups in accordance with current cis benchmark [\#186](https://github.com/dev-sec/ssh-baseline/pull/186) ([schurzi](https://github.com/schurzi))

**Merged pull requests:**

- Legacy Protocol statement is removed from version 7.6 and above, sinc… [\#185](https://github.com/dev-sec/ssh-baseline/pull/185) ([joubbi](https://github.com/joubbi))

## [2.6.1](https://github.com/dev-sec/ssh-baseline/tree/2.6.1) (2020-12-16)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.6.0...2.6.1)

**Closed issues:**

- Ubuntu 20.04 fails [\#183](https://github.com/dev-sec/ssh-baseline/issues/183)

**Merged pull requests:**

- Legacy Protocol statement is removed from version 7.6 and above, sinc… [\#184](https://github.com/dev-sec/ssh-baseline/pull/184) ([joubbi](https://github.com/joubbi))

## [2.6.0](https://github.com/dev-sec/ssh-baseline/tree/2.6.0) (2020-08-22)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.5.14...2.6.0)

**Implemented enhancements:**

- add support for ubuntu20.04 [\#181](https://github.com/dev-sec/ssh-baseline/pull/181) ([schurzi](https://github.com/schurzi))

**Closed issues:**

- undefined method `match?' for nil:NilClass - CentOs 7 [\#179](https://github.com/dev-sec/ssh-baseline/issues/179)

## [2.5.14](https://github.com/dev-sec/ssh-baseline/tree/2.5.14) (2020-08-07)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.5.13...2.5.14)

**Merged pull requests:**

- check for CRYPTO\_POLICY should also work, when not root [\#180](https://github.com/dev-sec/ssh-baseline/pull/180) ([schurzi](https://github.com/schurzi))

## [2.5.13](https://github.com/dev-sec/ssh-baseline/tree/2.5.13) (2020-07-23)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.5.12...2.5.13)

**Merged pull requests:**

- The release draft references the correct SHA [\#178](https://github.com/dev-sec/ssh-baseline/pull/178) ([micheelengronne](https://github.com/micheelengronne))

## [2.5.12](https://github.com/dev-sec/ssh-baseline/tree/2.5.12) (2020-07-22)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.5.11...2.5.12)

**Merged pull requests:**

- rework CRYPTO\_POLICY check to work with fedora [\#177](https://github.com/dev-sec/ssh-baseline/pull/177) ([schurzi](https://github.com/schurzi))

## [2.5.11](https://github.com/dev-sec/ssh-baseline/tree/2.5.11) (2020-07-16)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.5.10...2.5.11)

**Implemented enhancements:**

- add control for CRYPTO\_POLICY on RedHat [\#176](https://github.com/dev-sec/ssh-baseline/pull/176) ([schurzi](https://github.com/schurzi))

## [2.5.10](https://github.com/dev-sec/ssh-baseline/tree/2.5.10) (2020-07-16)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.5.9...2.5.10)

**Implemented enhancements:**

- use correct kex for RedHat/CentOS/Oracle Linux 8 [\#175](https://github.com/dev-sec/ssh-baseline/pull/175) ([schurzi](https://github.com/schurzi))

## [2.5.9](https://github.com/dev-sec/ssh-baseline/tree/2.5.9) (2020-07-04)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.5.8...2.5.9)

**Merged pull requests:**

- ssh host keys in a specific directory [\#174](https://github.com/dev-sec/ssh-baseline/pull/174) ([micheelengronne](https://github.com/micheelengronne))

## [2.5.8](https://github.com/dev-sec/ssh-baseline/tree/2.5.8) (2020-06-18)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.5.7...2.5.8)

**Implemented enhancements:**

- Add support for Archlinux [\#173](https://github.com/dev-sec/ssh-baseline/pull/173) ([mesaguy](https://github.com/mesaguy))

**Closed issues:**

- Support KEX for OpenSSH 8.0+ & quantum resistant KEX [\#144](https://github.com/dev-sec/ssh-baseline/issues/144)

## [2.5.7](https://github.com/dev-sec/ssh-baseline/tree/2.5.7) (2020-05-25)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.5.6...2.5.7)

**Merged pull requests:**

- OpenSSH 8.0 KEXs support [\#172](https://github.com/dev-sec/ssh-baseline/pull/172) ([sfuerte](https://github.com/sfuerte))

## [2.5.6](https://github.com/dev-sec/ssh-baseline/tree/2.5.6) (2020-05-20)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.5.5...2.5.6)

**Closed issues:**

- PR \#163 leads to failing sshd-14 check [\#169](https://github.com/dev-sec/ssh-baseline/issues/169)

**Merged pull requests:**

- ListenAddress should exist [\#165](https://github.com/dev-sec/ssh-baseline/pull/165) ([micheelengronne](https://github.com/micheelengronne))

## [2.5.5](https://github.com/dev-sec/ssh-baseline/tree/2.5.5) (2020-05-20)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.5.4...2.5.5)

**Closed issues:**

- Create release workflow [\#156](https://github.com/dev-sec/ssh-baseline/issues/156)

**Merged pull requests:**

- Use inspec.input to load the attribute [\#168](https://github.com/dev-sec/ssh-baseline/pull/168) ([micheelengronne](https://github.com/micheelengronne))

## [2.5.4](https://github.com/dev-sec/ssh-baseline/tree/2.5.4) (2020-05-19)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.5.3...2.5.4)

**Merged pull requests:**

- CHANGELOG for RELEASE done before the push to avoid breaking [\#167](https://github.com/dev-sec/ssh-baseline/pull/167) ([micheelengronne](https://github.com/micheelengronne))
- sshd custom port [\#164](https://github.com/dev-sec/ssh-baseline/pull/164) ([micheelengronne](https://github.com/micheelengronne))
- custom path for hostkeys [\#163](https://github.com/dev-sec/ssh-baseline/pull/163) ([micheelengronne](https://github.com/micheelengronne))

## [2.5.3](https://github.com/dev-sec/ssh-baseline/tree/2.5.3) (2020-05-19)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.5.2...2.5.3)

**Merged pull requests:**

- release trigger [\#166](https://github.com/dev-sec/ssh-baseline/pull/166) ([micheelengronne](https://github.com/micheelengronne))

## [2.5.2](https://github.com/dev-sec/ssh-baseline/tree/2.5.2) (2020-05-19)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.5.1...2.5.2)

**Merged pull requests:**

- changelog only triggered when release [\#162](https://github.com/dev-sec/ssh-baseline/pull/162) ([micheelengronne](https://github.com/micheelengronne))
- sshd\_config custom path [\#161](https://github.com/dev-sec/ssh-baseline/pull/161) ([micheelengronne](https://github.com/micheelengronne))
- Continuously updated changelog [\#160](https://github.com/dev-sec/ssh-baseline/pull/160) ([micheelengronne](https://github.com/micheelengronne))

## [2.5.1](https://github.com/dev-sec/ssh-baseline/tree/2.5.1) (2020-05-18)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.5.0...2.5.1)

**Merged pull requests:**

- Align versions everywhere in the project [\#159](https://github.com/dev-sec/ssh-baseline/pull/159) ([micheelengronne](https://github.com/micheelengronne))

## [2.5.0](https://github.com/dev-sec/ssh-baseline/tree/2.5.0) (2020-05-18)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.4.1...2.5.0)

**Closed issues:**

- Mozilla OpenSSH Guidelines [\#150](https://github.com/dev-sec/ssh-baseline/issues/150)
- Test SSHD running as another user [\#149](https://github.com/dev-sec/ssh-baseline/issues/149)
- New release [\#147](https://github.com/dev-sec/ssh-baseline/issues/147)
- Test for sha2 HMACs on RHEL 6 / CentOS 6 [\#145](https://github.com/dev-sec/ssh-baseline/issues/145)
- max\_auth\_tries is a string not numeric [\#139](https://github.com/dev-sec/ssh-baseline/issues/139)
- MaxAuthTries - Citation\(s\) for baseline choice. [\#137](https://github.com/dev-sec/ssh-baseline/issues/137)

**Merged pull requests:**

- API rate limiter debug [\#158](https://github.com/dev-sec/ssh-baseline/pull/158) ([micheelengronne](https://github.com/micheelengronne))
- Release github workflow [\#157](https://github.com/dev-sec/ssh-baseline/pull/157) ([micheelengronne](https://github.com/micheelengronne))
- In a container, sshd should not run as root [\#152](https://github.com/dev-sec/ssh-baseline/pull/152) ([micheelengronne](https://github.com/micheelengronne))
- ubuntu versions [\#151](https://github.com/dev-sec/ssh-baseline/pull/151) ([micheelengronne](https://github.com/micheelengronne))
- Use SHA2 HMACs in OpenSSH for RHEL family 6.5+ [\#146](https://github.com/dev-sec/ssh-baseline/pull/146) ([foonix](https://github.com/foonix))
- Support of CentOS 8 [\#143](https://github.com/dev-sec/ssh-baseline/pull/143) ([artem-sidorenko](https://github.com/artem-sidorenko))
- Move attribute to spec as local var [\#142](https://github.com/dev-sec/ssh-baseline/pull/142) ([kiwivogel](https://github.com/kiwivogel))
- Fix deprecations [\#141](https://github.com/dev-sec/ssh-baseline/pull/141) ([kiwivogel](https://github.com/kiwivogel))
- Issue 139 - Use cmp instead of be matcher to allow string matching  [\#140](https://github.com/dev-sec/ssh-baseline/pull/140) ([chbiel](https://github.com/chbiel))
- Issue 137 - MaxAuthTries Parameter. [\#138](https://github.com/dev-sec/ssh-baseline/pull/138) ([monobaila](https://github.com/monobaila))
- Debian 10 has Openssh 7.9 with deprecated UsePrivilegeSeparation [\#135](https://github.com/dev-sec/ssh-baseline/pull/135) ([artem-sidorenko](https://github.com/artem-sidorenko))
- Debian 10 support for ciphers, kex, macs [\#134](https://github.com/dev-sec/ssh-baseline/pull/134) ([artem-sidorenko](https://github.com/artem-sidorenko))

## [2.4.1](https://github.com/dev-sec/ssh-baseline/tree/2.4.1) (2019-05-16)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.4.0...2.4.1)

**Merged pull requests:**

- Bump version to 2.4.1 and switch to inspec 3 for check [\#131](https://github.com/dev-sec/ssh-baseline/pull/131) ([alexpop](https://github.com/alexpop))

## [2.4.0](https://github.com/dev-sec/ssh-baseline/tree/2.4.0) (2019-02-25)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.3.2...2.4.0)

**Closed issues:**

- need to account for sshd version when checking UseRoaming in `ssh_config` [\#121](https://github.com/dev-sec/ssh-baseline/issues/121)
- profile fails inspec check [\#101](https://github.com/dev-sec/ssh-baseline/issues/101)
- Deprecated option [\#95](https://github.com/dev-sec/ssh-baseline/issues/95)

**Merged pull requests:**

- 2.4.0 [\#124](https://github.com/dev-sec/ssh-baseline/pull/124) ([chris-rock](https://github.com/chris-rock))
- Allow prohibit-password as PermitRootLogin value [\#123](https://github.com/dev-sec/ssh-baseline/pull/123) ([jeremy-clerc](https://github.com/jeremy-clerc))
- UseRoaming is deprecated, only check on older versions [\#122](https://github.com/dev-sec/ssh-baseline/pull/122) ([rndmh3ro](https://github.com/rndmh3ro))
- Fix os detection [\#120](https://github.com/dev-sec/ssh-baseline/pull/120) ([IceBear2k](https://github.com/IceBear2k))
- Update issue templates [\#118](https://github.com/dev-sec/ssh-baseline/pull/118) ([rndmh3ro](https://github.com/rndmh3ro))
- Fixup of UsePrivilegeSeparation deprecation for Amazon [\#117](https://github.com/dev-sec/ssh-baseline/pull/117) ([artem-sidorenko](https://github.com/artem-sidorenko))
- Deprecated UsePrivilegeSeparation for Fedora/Amazon [\#116](https://github.com/dev-sec/ssh-baseline/pull/116) ([artem-sidorenko](https://github.com/artem-sidorenko))
- UseLogin is deprecated [\#114](https://github.com/dev-sec/ssh-baseline/pull/114) ([artem-sidorenko](https://github.com/artem-sidorenko))
- Add separate PrivilegeSeparation check for Ubuntu 1804 [\#113](https://github.com/dev-sec/ssh-baseline/pull/113) ([rndmh3ro](https://github.com/rndmh3ro))
- allow some customization of expected values depending on attributes [\#112](https://github.com/dev-sec/ssh-baseline/pull/112) ([juju4](https://github.com/juju4))
- Avoid checking deprecated optinos for OpenSSH \>=7.6 [\#110](https://github.com/dev-sec/ssh-baseline/pull/110) ([artem-sidorenko](https://github.com/artem-sidorenko))
- Avoid failing on EL 6 family and OpenSuse Leap 42 [\#109](https://github.com/dev-sec/ssh-baseline/pull/109) ([artem-sidorenko](https://github.com/artem-sidorenko))
- add debian 9 support [\#106](https://github.com/dev-sec/ssh-baseline/pull/106) ([rndmh3ro](https://github.com/rndmh3ro))
- adding ubuntu bionic support [\#104](https://github.com/dev-sec/ssh-baseline/pull/104) ([attachmentgenie](https://github.com/attachmentgenie))
- Initial support for Alpine Linux [\#102](https://github.com/dev-sec/ssh-baseline/pull/102) ([radhus](https://github.com/radhus))

## [2.3.2](https://github.com/dev-sec/ssh-baseline/tree/2.3.2) (2018-04-20)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.3.1...2.3.2)

**Merged pull requests:**

- Fix bogus success of sshd-47 on non Debian [\#100](https://github.com/dev-sec/ssh-baseline/pull/100) ([eramoto](https://github.com/eramoto))

## [2.3.1](https://github.com/dev-sec/ssh-baseline/tree/2.3.1) (2018-02-13)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.3.0...2.3.1)

**Closed issues:**

- No git tag for 2.3.0 [\#96](https://github.com/dev-sec/ssh-baseline/issues/96)

**Merged pull requests:**

- Modified the client\_alive\_interval default to suggested value [\#98](https://github.com/dev-sec/ssh-baseline/pull/98) ([iennae](https://github.com/iennae))
- Support Amazon Linux [\#97](https://github.com/dev-sec/ssh-baseline/pull/97) ([woneill](https://github.com/woneill))

## [2.3.0](https://github.com/dev-sec/ssh-baseline/tree/2.3.0) (2017-12-01)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.2.0...2.3.0)

**Closed issues:**

- OpenSSH 7.6 deprecated MACs [\#93](https://github.com/dev-sec/ssh-baseline/issues/93)

**Merged pull requests:**

- remove ripemd160 MAC from the macs66 list [\#94](https://github.com/dev-sec/ssh-baseline/pull/94) ([atomic111](https://github.com/atomic111))
- use recommended spdx license identifier [\#90](https://github.com/dev-sec/ssh-baseline/pull/90) ([chris-rock](https://github.com/chris-rock))
- CI: update to ruby 2.4.1 and rubocop 0.49 [\#89](https://github.com/dev-sec/ssh-baseline/pull/89) ([artem-sidorenko](https://github.com/artem-sidorenko))
- Support of OpenSuse Leap 42.2 [\#88](https://github.com/dev-sec/ssh-baseline/pull/88) ([artem-sidorenko](https://github.com/artem-sidorenko))

## [2.2.0](https://github.com/dev-sec/ssh-baseline/tree/2.2.0) (2017-05-08)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.1.1...2.2.0)

**Merged pull requests:**

- update copyright name [\#87](https://github.com/dev-sec/ssh-baseline/pull/87) ([chris-rock](https://github.com/chris-rock))
- update metadata [\#86](https://github.com/dev-sec/ssh-baseline/pull/86) ([chris-rock](https://github.com/chris-rock))
- restrict ruby testing to version 2.3.3 and update gemfile [\#85](https://github.com/dev-sec/ssh-baseline/pull/85) ([atomic111](https://github.com/atomic111))
- Proper tests for Opensuse leap 42.1 [\#84](https://github.com/dev-sec/ssh-baseline/pull/84) ([artem-sidorenko](https://github.com/artem-sidorenko))
- Fix check for os.darwin [\#83](https://github.com/dev-sec/ssh-baseline/pull/83) ([techraf](https://github.com/techraf))
- Add openssh definitions for macos [\#82](https://github.com/dev-sec/ssh-baseline/pull/82) ([artem-sidorenko](https://github.com/artem-sidorenko))
- Add support for oracle [\#80](https://github.com/dev-sec/ssh-baseline/pull/80) ([artem-sidorenko](https://github.com/artem-sidorenko))
- Algorithm/Hostkey tests for different platforms [\#79](https://github.com/dev-sec/ssh-baseline/pull/79) ([artem-sidorenko](https://github.com/artem-sidorenko))
- Test the strong DH primes [\#77](https://github.com/dev-sec/ssh-baseline/pull/77) ([artem-sidorenko](https://github.com/artem-sidorenko))
- Removal of DSA key [\#76](https://github.com/dev-sec/ssh-baseline/pull/76) ([artem-sidorenko](https://github.com/artem-sidorenko))
- Ignore inspec.lock file [\#73](https://github.com/dev-sec/ssh-baseline/pull/73) ([techraf](https://github.com/techraf))
- Remove the PAM deactivation enforcement [\#72](https://github.com/dev-sec/ssh-baseline/pull/72) ([artem-sidorenko](https://github.com/artem-sidorenko))

## [2.1.1](https://github.com/dev-sec/ssh-baseline/tree/2.1.1) (2016-12-22)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.1.0...2.1.1)

**Closed issues:**

- Compare ciphers as array? [\#70](https://github.com/dev-sec/ssh-baseline/issues/70)
- Error performing inspec exec https://github.com/dev-sec/tests-ssh-hardening [\#66](https://github.com/dev-sec/ssh-baseline/issues/66)

**Merged pull requests:**

- update profile metadata & tooling [\#71](https://github.com/dev-sec/ssh-baseline/pull/71) ([chris-rock](https://github.com/chris-rock))
- update Gemfile and remove ruby 1.9.3 support [\#69](https://github.com/dev-sec/ssh-baseline/pull/69) ([arlimus](https://github.com/arlimus))
- Test server config for Banner and DebianBanner [\#67](https://github.com/dev-sec/ssh-baseline/pull/67) ([tsenart](https://github.com/tsenart))
- pin rack version [\#65](https://github.com/dev-sec/ssh-baseline/pull/65) ([chris-rock](https://github.com/chris-rock))
- rename sshd-30 [\#64](https://github.com/dev-sec/ssh-baseline/pull/64) ([attachmentgenie](https://github.com/attachmentgenie))
- Fixing inspec tests for ubuntu hosts [\#63](https://github.com/dev-sec/ssh-baseline/pull/63) ([attachmentgenie](https://github.com/attachmentgenie))

## [2.1.0](https://github.com/dev-sec/ssh-baseline/tree/2.1.0) (2016-07-27)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/2.0.0...2.1.0)

**Closed issues:**

- ListenAddress [\#45](https://github.com/dev-sec/ssh-baseline/issues/45)

**Merged pull requests:**

- Use new ciphers, kex, macs and priv separation sandbox for redhat family 7 [\#62](https://github.com/dev-sec/ssh-baseline/pull/62) ([atomic111](https://github.com/atomic111))
- Fixing typo in sshd\_spec.rb [\#61](https://github.com/dev-sec/ssh-baseline/pull/61) ([brimstone](https://github.com/brimstone))
- Fix: Issue ListenAddress \#45 \(\#45\) and  added check for SSH Client Bug CVE-2016-0777 and CVE-2016-0778  [\#60](https://github.com/dev-sec/ssh-baseline/pull/60) ([atomic111](https://github.com/atomic111))
- changed from hardening-io to dev-sec in README.md and added ubuntu and centos version to ssh\_crypto.rb [\#59](https://github.com/dev-sec/ssh-baseline/pull/59) ([atomic111](https://github.com/atomic111))

## [2.0.0](https://github.com/dev-sec/ssh-baseline/tree/2.0.0) (2016-04-28)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/1.2.0...2.0.0)

**Fixed bugs:**

- bugfix: use new inspec load mechanism [\#58](https://github.com/dev-sec/ssh-baseline/pull/58) ([chris-rock](https://github.com/chris-rock))

**Merged pull requests:**

- migrate to InSpec profile [\#56](https://github.com/dev-sec/ssh-baseline/pull/56) ([chris-rock](https://github.com/chris-rock))

## [1.2.0](https://github.com/dev-sec/ssh-baseline/tree/1.2.0) (2016-04-25)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/1.1.1...1.2.0)

**Closed issues:**

- No easy way to install Ansible on all OS's [\#47](https://github.com/dev-sec/ssh-baseline/issues/47)

**Merged pull requests:**

- 1.2.0 [\#57](https://github.com/dev-sec/ssh-baseline/pull/57) ([chris-rock](https://github.com/chris-rock))
- Symlinks real suite names to "default" [\#55](https://github.com/dev-sec/ssh-baseline/pull/55) ([conorsch](https://github.com/conorsch))
- complete inspec tests [\#52](https://github.com/dev-sec/ssh-baseline/pull/52) ([atomic111](https://github.com/atomic111))

## [1.1.1](https://github.com/dev-sec/ssh-baseline/tree/1.1.1) (2015-01-14)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/1.1.0...1.1.1)

## [1.1.0](https://github.com/dev-sec/ssh-baseline/tree/1.1.0) (2015-01-12)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/1.0.0...1.1.0)

**Closed issues:**

- undefined method `backend' for main:Object [\#32](https://github.com/dev-sec/ssh-baseline/issues/32)

**Merged pull requests:**

- bugfix: lint error [\#29](https://github.com/dev-sec/ssh-baseline/pull/29) ([chris-rock](https://github.com/chris-rock))

## [1.0.0](https://github.com/dev-sec/ssh-baseline/tree/1.0.0) (2014-08-13)

[Full Changelog](https://github.com/dev-sec/ssh-baseline/compare/dd756df8ed36e73384789da88353405998bc134b...1.0.0)

**Closed issues:**

- HostKeys and OSes [\#13](https://github.com/dev-sec/ssh-baseline/issues/13)
- Comment-tests causing false-positives [\#5](https://github.com/dev-sec/ssh-baseline/issues/5)
- Unify required crypto for ssh server and client [\#4](https://github.com/dev-sec/ssh-baseline/issues/4)
- Add testing of ssh client config [\#3](https://github.com/dev-sec/ssh-baseline/issues/3)

**Merged pull requests:**

- bugfix: unlock user accounts during chef runs [\#28](https://github.com/dev-sec/ssh-baseline/pull/28) ([arlimus](https://github.com/arlimus))
- test for UsePAM disabled [\#27](https://github.com/dev-sec/ssh-baseline/pull/27) ([arlimus](https://github.com/arlimus))
- bugfix sed command location [\#26](https://github.com/dev-sec/ssh-baseline/pull/26) ([arlimus](https://github.com/arlimus))
- Fix puppet user unlock [\#25](https://github.com/dev-sec/ssh-baseline/pull/25) ([arlimus](https://github.com/arlimus))
- bugfix: unlock user accounts on test systems [\#24](https://github.com/dev-sec/ssh-baseline/pull/24) ([arlimus](https://github.com/arlimus))
- Fix matches [\#23](https://github.com/dev-sec/ssh-baseline/pull/23) ([arlimus](https://github.com/arlimus))
- update and fix rubocop [\#22](https://github.com/dev-sec/ssh-baseline/pull/22) ([ehaselwanter](https://github.com/ehaselwanter))
- common validator for client and server config [\#21](https://github.com/dev-sec/ssh-baseline/pull/21) ([chris-rock](https://github.com/chris-rock))
- add robocop rake task [\#20](https://github.com/dev-sec/ssh-baseline/pull/20) ([chris-rock](https://github.com/chris-rock))
- add ruby gem source [\#19](https://github.com/dev-sec/ssh-baseline/pull/19) ([chris-rock](https://github.com/chris-rock))
- added Telekom Security Requirement numbers to the corresponding kitchen test [\#18](https://github.com/dev-sec/ssh-baseline/pull/18) ([atomic111](https://github.com/atomic111))
- add tests for debian 6 and 7 [\#17](https://github.com/dev-sec/ssh-baseline/pull/17) ([arlimus](https://github.com/arlimus))
- add format html option [\#16](https://github.com/dev-sec/ssh-baseline/pull/16) ([ehaselwanter](https://github.com/ehaselwanter))
- remove host keys from checks [\#15](https://github.com/dev-sec/ssh-baseline/pull/15) ([arlimus](https://github.com/arlimus))
- make the integration tests even more useful with standalone invocation [\#14](https://github.com/dev-sec/ssh-baseline/pull/14) ([ehaselwanter](https://github.com/ehaselwanter))
- Tests update [\#12](https://github.com/dev-sec/ssh-baseline/pull/12) ([arlimus](https://github.com/arlimus))
- relax permissions on /etc/ssh and files [\#11](https://github.com/dev-sec/ssh-baseline/pull/11) ([arlimus](https://github.com/arlimus))
- add lockfiles and delete them from tree [\#9](https://github.com/dev-sec/ssh-baseline/pull/9) ([ehaselwanter](https://github.com/ehaselwanter))
- streamline rubocop, fix issue which comes with this change [\#8](https://github.com/dev-sec/ssh-baseline/pull/8) ([ehaselwanter](https://github.com/ehaselwanter))
- rubocop fixes [\#7](https://github.com/dev-sec/ssh-baseline/pull/7) ([ehaselwanter](https://github.com/ehaselwanter))
- use a per suite manifest [\#6](https://github.com/dev-sec/ssh-baseline/pull/6) ([ehaselwanter](https://github.com/ehaselwanter))
- changed AllowTcpForwarding and AllowAgentForwarding from yes to no [\#2](https://github.com/dev-sec/ssh-baseline/pull/2) ([atomic111](https://github.com/atomic111))
- move the ssh tests to this new central location [\#1](https://github.com/dev-sec/ssh-baseline/pull/1) ([ehaselwanter](https://github.com/ehaselwanter))



\* *This Changelog was automatically generated by [github_changelog_generator](https://github.com/github-changelog-generator/github-changelog-generator)*
