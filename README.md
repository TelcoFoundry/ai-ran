# 5G radio access network

Telco Foundry · [Website](https://www.telcofoundry.com/)

On Linux with the Go 1.25 toolchain, Make and a C compiler, run `GOTOOLCHAIN=go1.25.11 make -f cpu.mk odu ocu ric` for the 64-UE reference build. The RIC is in `ric/`, the scheduler in `odu/c/src/sched/`, and radio apps in `examples/` and `dapps/`. The software build uses the CPU path. A physical radio and accelerated PHY need their own integration.

## License

First-party source is licensed under [GPL-3.0-only](LICENSE). See [NOTICE](NOTICE) for attribution.
