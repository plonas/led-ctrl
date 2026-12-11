## Project technology

- RTOS: Zephyr
- SDK: Nordic nRF Connect SDK
- Matter: Nordic Matter add-on
- Networking: OpenThread
- Commissioning: Bluetooth LE
- Build system: West, CMake, Ninja, Sysbuild
- Configuration: Kconfig and Devicetree

## Workspace rules

- This repository is the West manifest repository.
- External dependencies are managed through west.yml.
- Never modify external SDK repositories.
- Do not upgrade dependencies without approval.
- Verify API usage against the local SDK source code.

## Zephyr rules

- Use Devicetree for hardware configuration.
- Do not hardcode GPIO numbers in application logic.
- Use Kconfig for compile-time feature configuration.
- Respect execution context and ISR restrictions.
- Prefer event-driven mechanisms over polling.
- Do not modify generated build files.

## Matter rules

- Keep Matter callbacks separate from application logic.
- Respect Matter stack thread-safety requirements.
- Keep the Matter data model consistent with the
  device functionality.
- Do not commit device private keys or credentials.
- Consider Thread and Matter power-saving mechanisms.

## Verification

- Build the firmware after implementation changes.
- Inspect generated Kconfig and Devicetree if needed.
- Report Flash and RAM usage changes when relevant.
- Never flash or erase hardware without approval.
- Report all behavior requiring hardware validation.
