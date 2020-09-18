# Kata 2.0 Release Planning

| Release | Target Date | Released Features | Comments |
|:-:|:-:|:-:|:-:|
|alpha1|June 5|rust-agent + ttrpc||
|alpha2|June 26|repository consolidation + ci||
|alpha3|July 17|kata metrics||
|rc0|September 18| cgroups-v2, OOM events, guest hooks |feature freeze + agent proto freeze|
|rc1|October 2||bugfix|
|2.0|October 16||Virtual Open Infrastructure Summit on Oct 19-23, 2020|


## Project Issue Kanban
* https://github.com/kata-containers/kata-containers/projects/2

## Planned features
* [rust-agent cgroupv2 support](https://github.com/kata-containers/kata-containers/issues/146)
* [rust-agent should support GetOOMEvent](https://github.com/kata-containers/kata-containers/issues/357)
* [rust-agent: guest hook support](https://github.com/kata-containers/kata-containers/issues/475)

## Postponed features
* [Image pulling inside sandbox](https://github.com/kata-containers/kata-containers/issues/149)
* [Better IO stream handling](https://github.com/kata-containers/kata-containers/issues/151)