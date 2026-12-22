# Support

Need help setting up or troubleshooting **RaySteal**?

- **Documentation:** [https://rayastra.github.io/RaySteal/](https://rayastra.github.io/RaySteal/)
- **Questions & Community Help:** [GitHub Discussions](https://github.com/RayAstra/RaySteal/discussions)
- **Bug Reports:** [GitHub Issues](https://github.com/RayAstra/RaySteal/issues)
- **Security Issues:** See [SECURITY.md](SECURITY.md)

## Quick Troubleshooting

- **Java version mismatch:** Use **Java 21** for Minecraft `1.21`–`1.21.11` and **Java 25** for Minecraft `26.1.1`–`26.4.1`.
- **Upgrading from 1.0.1:** Back up `plugins/RaySteal/` before replacing the JAR. RaySteal automatically backs up and migrates old config, message, and eliminated player files.
- **Invalid config after editing:** Run `/rs reload` — if a syntax error exists, RaySteal keeps your previous working config and prints the problem in console.
- **Error reference code:** If a player sees `Something went wrong. Reference: ERR-XXXX`, search your server console log for `[ERR-XXXX]` to find full details.
