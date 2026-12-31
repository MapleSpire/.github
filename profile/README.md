<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MapleSpire/maplespire/main/public/brand/maplespire-mark-dark.svg">
    <img src="https://raw.githubusercontent.com/MapleSpire/maplespire/main/public/brand/maplespire-mark.svg" width="29" alt="">
  </picture>
  MapleSpire
</h1>

<p align="center">
  <strong>Draw your architecture in 2D. Walk your team through it in 3D.</strong><br>
  Open-source C4 modelling for teams. Work together live or offline in <a href="https://github.com/MapleSpire/maplespire/blob/main/src/lib/i18n/languages.ts">11 languages</a>.
</p>

<p align="center">
  <a href="https://app.maplespire.ca/"><strong>Try the demo</strong></a> ·
  <a href="https://github.com/MapleSpire/maplespire#try-box-office">Try the sample</a> ·
  <a href="https://www.youtube.com/watch?v=ZCAHP50Zly8">Video tour</a> ·
  <a href="https://github.com/MapleSpire/maplespire/blob/main/docs/getting-started.md">Self-host</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MapleSpire/maplespire/main/docs/screenshots/box-office-c4-overview-dark.webp">
    <img src="https://raw.githubusercontent.com/MapleSpire/maplespire/main/docs/screenshots/box-office-c4-overview.webp" alt="Box Office in 3D. The web shop and mobile app connect to Booking API, which charges cards through Stripe and writes to Tickets." width="100%">
  </picture>
  <br><sub>Box Office in 3D · C4 Model · Development preview · <a href="https://github.com/MapleSpire/maplespire#compare-diagram-themes">See other themes</a></sub>
</p>

## From checkout to the door

A customer books a seat in the **Web shop**. The **Booking API** charges the
card through **Stripe** and saves the ticket in **Tickets**. At the door, a
scanner reads the ticket code. **Which service marks the ticket as used?**

[Open the Box Office sample](https://github.com/MapleSpire/maplespire#try-box-office)
and play **Buy a ticket**. In **Dependencies**, select **Tickets** above the graph.
You'll find **Entry API** alongside **Booking API**, even though the two
services appear on different diagrams.

<p align="center">
  <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MapleSpire/maplespire/main/docs/screenshots/box-office-neon-2d-dark.webp"> <img src="https://raw.githubusercontent.com/MapleSpire/maplespire/main/docs/screenshots/box-office-neon-2d.webp" alt="The same Ticket sales diagram in the Neon City theme. Web shop and Mobile app connect to Booking API, which calls Stripe and writes to Tickets." width="100%"> </picture>
  <br><sub>Same model in the 2D editor · Neon City · Development preview</sub>
</p>

Rename **Tickets** in **Ticket sales** and open **At the door**. The new name
appears in both diagrams. Each diagram keeps its own layout and theme.

<details>
<summary><strong>See three more 3D themes</strong></summary>

| Studio | Sketch | 8-Bit Retro |
| :---: | :---: | :---: |
| <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MapleSpire/maplespire/main/docs/screenshots/box-office-studio-3d-dark.webp"> <img src="https://raw.githubusercontent.com/MapleSpire/maplespire/main/docs/screenshots/box-office-studio-3d.webp" alt="Ticket sales in 3D with the Studio theme." width="100%"> </picture> | <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MapleSpire/maplespire/main/docs/screenshots/box-office-sketch-3d-dark.webp"> <img src="https://raw.githubusercontent.com/MapleSpire/maplespire/main/docs/screenshots/box-office-sketch-3d.webp" alt="Ticket sales in 3D with the Sketch theme." width="100%"> </picture> | <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MapleSpire/maplespire/main/docs/screenshots/box-office-retro-3d-dark.webp"> <img src="https://raw.githubusercontent.com/MapleSpire/maplespire/main/docs/screenshots/box-office-retro-3d.webp" alt="Ticket sales in 3D with the 8-Bit Retro theme." width="100%"> </picture> |

[Compare the 2D and 3D views](https://github.com/MapleSpire/maplespire#compare-diagram-themes)

</details>

## Build with MapleSpire

- **[Application](https://github.com/MapleSpire/maplespire)** · Review drafts, record decisions and share interactive read-only views. Export a compact diagram for a slide or a detailed one for a design review. Licensed under [AGPL-3.0-or-later](https://github.com/MapleSpire/maplespire/blob/main/LICENSE).
- **[Structurizr and Git](https://github.com/MapleSpire/maplespire/blob/main/docs/structurizr-git-sync.md)** · Import a DSL workspace and send supported edits back to Bitbucket Cloud as a pull request.
- **[AI Assist and MCP](https://github.com/MapleSpire/maplespire/blob/main/docs/ai-assist.md)** · Connect your own provider or let an MCP client explore the model.
- **[Website](https://github.com/MapleSpire/maplespire-website)** · Help improve [maplespire.ca](https://maplespire.ca/) and its translations.

[GitHub Sponsors](https://github.com/sponsors/MapleSpire) fund development.
Pro and Business sponsors get deployment guides, operations runbooks and
infrastructure kits for AWS, Azure and Kubernetes.

[Contact us](mailto:support@maplespire.ca) · [MapleSpire on YouTube](https://www.youtube.com/@MapleSpire)
