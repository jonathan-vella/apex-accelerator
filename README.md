# APEX Accelerator (Deprecated & Archived)

This template repository is deprecated and archived. APEX now ships as a self-contained **Agent Plugins 1.0.0** package (`apex@apex-plugins`) across VS Code, GitHub Copilot CLI, and GitHub Copilot App — no template repository or weekly sync workflow is needed.

## Migrate to APEX (3 steps)

1. Add the marketplace:
   ```bash
   copilot plugin marketplace add jonathan-vella/apex-plugins
   ```
2. Install APEX:
   ```bash
   copilot plugin install apex@apex-plugins
   ```
3. Onboard any greenfield or brownfield repository:
   ```text
   /apex-onboard
   ```

## Links

- **APEX source & authoring repository:** https://github.com/jonathan-vella/apex
- **Documentation:** https://apexops.pro/
- **Agent Plugins marketplace:** https://github.com/jonathan-vella/apex-plugins
- **Legacy baseline:** preserved on branch [`legacy`](https://github.com/jonathan-vella/apex-accelerator/tree/legacy) and tag [`legacy-final`](https://github.com/jonathan-vella/apex-accelerator/releases/tag/legacy-final)