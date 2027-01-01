# Changelog

## [1.2.90](https://github.com/mcp-hangar/docs/compare/v1.2.89...v1.2.90) (2027-01-01)


### Changed

* **guides:** bring over upgrade notes for the latest release ([2f24379](https://github.com/mcp-hangar/docs/commit/2f243795187ede5d945518cef9d38cd95ec6b1b8))
* **guides:** make the quickstart run as pasted, in zsh and for cursor ([db1ca50](https://github.com/mcp-hangar/docs/commit/db1ca50657b77c56cecc446437e7c99ca6adb96e))
* **reference:** describe three-digest pins and the other 2.44.0 changes ([6a02e7e](https://github.com/mcp-hangar/docs/commit/6a02e7e436d19dad880f235141f5e56e7a3110b0))
* **reference:** regenerate the conformance pass table from core's run on main ([8308cdd](https://github.com/mcp-hangar/docs/commit/8308cddd8e472ac998e253e8f70044cd14fa1cdf))
* **reference:** regenerate the conformance pass table from core's run on main ([036a185](https://github.com/mcp-hangar/docs/commit/036a18545ab4f666770412752f89626976312071))
* **reference:** regenerate the released-artifacts matrix from GHCR ([f8bc891](https://github.com/mcp-hangar/docs/commit/f8bc8918f658ae92f1a777128daadd63a6b41d6c))
* **repo:** use the approved product description ([2e57653](https://github.com/mcp-hangar/docs/commit/2e57653edbe56ce5cd6a8456df42dcb70c1818fe))

## [1.2.89](https://github.com/mcp-hangar/docs/compare/v1.2.88...v1.2.89) (2026-12-29)


### Fixed

* **ci:** keep manual commits on an open upgrade-guide sync pr ([a7aab3c](https://github.com/mcp-hangar/docs/commit/a7aab3cde795a7b4c8801a9ce8751ab1d4f46c60))


### Changed

* **architecture:** accept adr-032, adr-033 and adr-034 ([46e17c6](https://github.com/mcp-hangar/docs/commit/46e17c6bf60cfb25f516a3ccedce836ea23809c4))
* **guides:** add metric-to-trace, scenario and tail-sampling diagnosis to the tracing runbook ([05e436c](https://github.com/mcp-hangar/docs/commit/05e436c6ea57045957a196d4dc9c25868a8c437a))
* **guides:** document the input_required outcome of a tool call ([7a4833d](https://github.com/mcp-hangar/docs/commit/7a4833d10cc2be6fa0e3609a646ac3e112061922))
* **guides:** publish the 2.43.0 upgrade notes and re-read the gated pages ([9a931e8](https://github.com/mcp-hangar/docs/commit/9a931e8cee9b87736f802dcccdfc5cc66972622c)), refs [#730](https://github.com/mcp-hangar/docs/issues/730)
* **guides:** run the external OIDC recipe on Keycloak 26.8.3 ([7134bca](https://github.com/mcp-hangar/docs/commit/7134bca5892d98d79c63abb80b2581b3d8a37d35)), refs [#713](https://github.com/mcp-hangar/docs/issues/713)
* **guides:** say a successful front-door call logs three lines at INFO ([636d3ca](https://github.com/mcp-hangar/docs/commit/636d3ca719f24485c6598bca853fb7fa07cb310a))
* **guides:** state what init needs and refresh the install page ([6c9680a](https://github.com/mcp-hangar/docs/commit/6c9680ac56102496ec7642680d6581f0f69bafb4))
* **reference:** describe a tool withheld at its first pin ([cc7c58b](https://github.com/mcp-hangar/docs/commit/cc7c58b94491788aa8a91de367689ba4292e30e9))
* **reference:** regenerate the conformance pass table from core's run on main ([9de4024](https://github.com/mcp-hangar/docs/commit/9de40241fb0d685f7a124bab5650a8e6ae02f089))
* **reference:** regenerate the released-artifacts matrix from GHCR ([f55a273](https://github.com/mcp-hangar/docs/commit/f55a273950b03ac4b76c06f95de8c1a83f6b6067))
* **reference:** regenerate the released-artifacts matrix from GHCR ([4978fd6](https://github.com/mcp-hangar/docs/commit/4978fd65d646cf9f3968639addda5db8d708a89d))

## [1.2.88](https://github.com/mcp-hangar/docs/compare/v1.2.87...v1.2.88) (2026-12-16)


### Changed

* **architecture:** adr-032 -- configuration is one typed model, and 3.0.0 refuses what it cannot read ([#702](https://github.com/mcp-hangar/docs/issues/702)) ([12b1e9a](https://github.com/mcp-hangar/docs/commit/12b1e9ab6691acada1f7823073d6375cb8ea4dc7))
* **architecture:** adr-033 -- a pin tells a structural change from a description change ([#704](https://github.com/mcp-hangar/docs/issues/704)) ([44f15b5](https://github.com/mcp-hangar/docs/commit/44f15b51d469d31045b87b18b941eda82ad1d38f))
* **architecture:** adr-034 -- hangar terminates the caller's token and presents its own credential upstream ([#705](https://github.com/mcp-hangar/docs/issues/705)) ([91cbebc](https://github.com/mcp-hangar/docs/commit/91cbebc165b38535670bb69751b28ac95a7fe5cb))
* **guides:** bring over upgrade notes for the latest release ([03b2f38](https://github.com/mcp-hangar/docs/commit/03b2f387e946063895f1e49b08a631ca71eb0e6a))
* **guides:** say that L7 rules and payload_size read a retry's inputResponses ([1b9fc7a](https://github.com/mcp-hangar/docs/commit/1b9fc7a0ad5792da816166da7ed5cc870a2607d6))
* **guides:** use the chart's gateway-only networkpolicy in the xbackend recipe ([4033f11](https://github.com/mcp-hangar/docs/commit/4033f11e4915416f392c2b1dc2a67f60a9660b32))
* **reference:** document the invalid_definition withheld reason and the definition gates ([2ef2288](https://github.com/mcp-hangar/docs/commit/2ef2288b66ca4a44c3ee7844cc97d94a8e2228c2))
* **reference:** regenerate the conformance pass table from core's run on main ([8dbc98f](https://github.com/mcp-hangar/docs/commit/8dbc98fc8b1184844283eeb609f13aafa81c0ecd))
* **reference:** regenerate the released-artifacts matrix from GHCR ([5de06a7](https://github.com/mcp-hangar/docs/commit/5de06a76120d9c04b4e19d527d324b98ec4ede38))
* **repo:** use one MCP gateway tagline across docs index and overview ([09f189c](https://github.com/mcp-hangar/docs/commit/09f189ca92971168505b458b5cc45a1e19ba6e99))

## [1.2.87](https://github.com/mcp-hangar/docs/compare/v1.2.86...v1.2.87) (2026-12-12)


### Changed

* **guides:** bring over upgrade notes for the latest release ([2cb6437](https://github.com/mcp-hangar/docs/commit/2cb643725aa6e99f49ae1af77870e3729684384d))
* **reference:** regenerate the conformance pass table from core's run on main ([34706a5](https://github.com/mcp-hangar/docs/commit/34706a518ca114d1ad2fec08b9dcfe5b5c2dca52))
* **reference:** regenerate the conformance pass table from core's run on main ([#698](https://github.com/mcp-hangar/docs/issues/698)) ([2065b1d](https://github.com/mcp-hangar/docs/commit/2065b1d57475df8fd899693bf818775c78d4d8bc))
* **reference:** regenerate the released-artifacts matrix from GHCR ([466b88d](https://github.com/mcp-hangar/docs/commit/466b88d7958e76ed1be9779de05cb48a96012312))

## [1.2.86](https://github.com/mcp-hangar/docs/compare/v1.2.85...v1.2.86) (2026-12-07)


### Changed

* **reference:** regenerate the conformance pass table from core's run on main ([#692](https://github.com/mcp-hangar/docs/issues/692)) ([dc25e5b](https://github.com/mcp-hangar/docs/commit/dc25e5b4730b334c51503c570cbefb5ff342140e))

## [1.2.85](https://github.com/mcp-hangar/docs/compare/v1.2.84...v1.2.85) (2026-12-03)


### Changed

* **reference:** regenerate the conformance pass table from core's run on main ([#689](https://github.com/mcp-hangar/docs/issues/689)) ([376cf0e](https://github.com/mcp-hangar/docs/commit/376cf0e43c39719136fde8cfd1f55a8ed41f88b1))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#688](https://github.com/mcp-hangar/docs/issues/688)) ([82647d7](https://github.com/mcp-hangar/docs/commit/82647d7131d66b3ba770698bb70a989371943de3))

## [1.2.84](https://github.com/mcp-hangar/docs/compare/v1.2.83...v1.2.84) (2026-11-23)


### Changed

* **architecture:** adr-020 -- a row the file claimed is an overlay, not a registration ([68f9f93](https://github.com/mcp-hangar/docs/commit/68f9f93ae20d91f5d4a30beffa6ed1efd973c1b9))
* **reference:** regenerate the conformance pass table from core's run on main ([2802117](https://github.com/mcp-hangar/docs/commit/280211783d67aab341b6f66cbef9f49e52eabe8b))

## [1.2.83](https://github.com/mcp-hangar/docs/compare/v1.2.82...v1.2.83) (2026-11-23)


### Changed

* **guides:** add a recipe for hangar as the xbackend behind kube-agentic-networking ([#674](https://github.com/mcp-hangar/docs/issues/674)) ([d27a403](https://github.com/mcp-hangar/docs/commit/d27a4039396ac89c6869ae14688b120b1703d307))
* **guides:** bring over upgrade notes for the latest release ([e307945](https://github.com/mcp-hangar/docs/commit/e30794537efb8ac61315ba3a4271632a563b70a0))
* **guides:** describe the observed-block backstop probe and its quickstart output ([75ca788](https://github.com/mcp-hangar/docs/commit/75ca78857e554423bf538a9f468b6807f7bfe1a1))
* **guides:** say what kindnet enforces and where its first-connection window applies ([#676](https://github.com/mcp-hangar/docs/issues/676)) ([78db533](https://github.com/mcp-hangar/docs/commit/78db533e9628ab20156ec3ef9171b01bcad4c37e))
* **guides:** state the quickstart operator chart version as history, not as the current default ([f81f7e1](https://github.com/mcp-hangar/docs/commit/f81f7e1ba9b69b8915b904a6edb70eb05cd9261d)), closes [#684](https://github.com/mcp-hangar/docs/issues/684)
* **reference:** publish the front_door server legs on the conformance page ([#681](https://github.com/mcp-hangar/docs/issues/681)) ([d22655a](https://github.com/mcp-hangar/docs/commit/d22655ae544b72bd60a353953d31fda0f09cdd42))
* **reference:** publish the generated MCP conformance pass table ([0b3a5d6](https://github.com/mcp-hangar/docs/commit/0b3a5d6c3cc6884f0d3988923fc45d0716584a91))
* **reference:** regenerate the released-artifacts matrix from GHCR ([297eacd](https://github.com/mcp-hangar/docs/commit/297eacd2679175aa5932ce061f63ddc1e5fd6e23))
* **reference:** say that approvals are tenant-scoped and a global grant does not widen them ([#678](https://github.com/mcp-hangar/docs/issues/678)) ([4c1516f](https://github.com/mcp-hangar/docs/commit/4c1516f4786ce1d67984d04f99646ec3f33240de)), closes [#677](https://github.com/mcp-hangar/docs/issues/677)

## [1.2.82](https://github.com/mcp-hangar/docs/compare/v1.2.81...v1.2.82) (2026-11-21)


### Changed

* **guides:** bring over upgrade notes for the latest release ([a57fe3e](https://github.com/mcp-hangar/docs/commit/a57fe3e469caa90dff2324fa7b66eb70fa9f6147))
* **guides:** describe the approval hold as core 2.39.1 runs it ([fc698ff](https://github.com/mcp-hangar/docs/commit/fc698ff453a03fbf28957c09de713fe027b4b671))
* **guides:** say which tools a re-registered server lists on a front door ([8da7612](https://github.com/mcp-hangar/docs/commit/8da7612707b8126e6b7aba1ab094de4eda14593b))
* **reference:** regenerate the released-artifacts matrix from GHCR ([f16e788](https://github.com/mcp-hangar/docs/commit/f16e788b0d343c2e7b633409b5dbd13d7e85bc60))
* **reference:** regenerate the released-artifacts matrix from GHCR ([48039fa](https://github.com/mcp-hangar/docs/commit/48039facaa612b7882c3752730b2b2def77c620e))

## [1.2.81](https://github.com/mcp-hangar/docs/compare/v1.2.80...v1.2.81) (2026-11-18)


### Changed

* **guides:** bring over upgrade notes for the latest release ([0cf48b0](https://github.com/mcp-hangar/docs/commit/0cf48b0ca633191330805cae5267a7a1156d3fef))
* **guides:** bring over upgrade notes for the latest release ([#652](https://github.com/mcp-hangar/docs/issues/652)) ([b7a5b31](https://github.com/mcp-hangar/docs/commit/b7a5b3128499f02fea4873a04386045810821b7a))
* **guides:** describe the stateless upstream era and header exposure on hangar_call ([#654](https://github.com/mcp-hangar/docs/issues/654)) ([09349d1](https://github.com/mcp-hangar/docs/commit/09349d1e227407b80545281beb3db3e5b0c70f96))
* **reference:** regenerate the released-artifacts matrix from GHCR ([aab56bd](https://github.com/mcp-hangar/docs/commit/aab56bdb8bb288fd587e5c1912cdcb8838df3892))
* **reference:** regenerate the released-artifacts matrix from GHCR ([d2db710](https://github.com/mcp-hangar/docs/commit/d2db7101750011deb6f5d99801660fc0da966f08))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#655](https://github.com/mcp-hangar/docs/issues/655)) ([1619930](https://github.com/mcp-hangar/docs/commit/16199303ea9b5d93f8385c531c8d663b97fcb512))

## [1.2.80](https://github.com/mcp-hangar/docs/compare/v1.2.79...v1.2.80) (2026-11-15)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#649](https://github.com/mcp-hangar/docs/issues/649)) ([612b014](https://github.com/mcp-hangar/docs/commit/612b014c1ee8c22745433c16eb16058a5a624e49))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#651](https://github.com/mcp-hangar/docs/issues/651)) ([00ba270](https://github.com/mcp-hangar/docs/commit/00ba27087c0aeda68bfba161f60158f6de90d8c7))
* **repo:** describe Hangar as a policy enforcement plane for MCP ([#648](https://github.com/mcp-hangar/docs/issues/648)) ([80a9855](https://github.com/mcp-hangar/docs/commit/80a9855907fe14a16f1ed5ce08b1b831f3b5c9f4))

## [1.2.79](https://github.com/mcp-hangar/docs/compare/v1.2.78...v1.2.79) (2026-11-15)


### Changed

* **guides:** bind the everything server for a gateway in another container ([#643](https://github.com/mcp-hangar/docs/issues/643)) ([d4b76e3](https://github.com/mcp-hangar/docs/commit/d4b76e33c6b4afcc77f8eaf28d4a4e1761ab047c))
* **guides:** bring over upgrade notes for the latest release ([#645](https://github.com/mcp-hangar/docs/issues/645)) ([09176aa](https://github.com/mcp-hangar/docs/commit/09176aa867e5848d90cbba681c9cd8fae2e6896c))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#646](https://github.com/mcp-hangar/docs/issues/646)) ([c7932f6](https://github.com/mcp-hangar/docs/commit/c7932f61af4b200972e859a19a24cbd0de065f24))

## [1.2.78](https://github.com/mcp-hangar/docs/compare/v1.2.77...v1.2.78) (2026-11-15)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#639](https://github.com/mcp-hangar/docs/issues/639)) ([ca7be1a](https://github.com/mcp-hangar/docs/commit/ca7be1ae3c4b719b14f30280b65cbec65a7493e1))
* **guides:** document opt-in flat projection and fix front-door examples ([#640](https://github.com/mcp-hangar/docs/issues/640)) ([671cd3f](https://github.com/mcp-hangar/docs/commit/671cd3fb6905150cb0dbe2d2119eddf42be1dac1))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#642](https://github.com/mcp-hangar/docs/issues/642)) ([299d250](https://github.com/mcp-hangar/docs/commit/299d25076e98ff7b789caee0dba2e0819ddc0410))

## [1.2.77](https://github.com/mcp-hangar/docs/compare/v1.2.76...v1.2.77) (2026-11-14)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#637](https://github.com/mcp-hangar/docs/issues/637)) ([47eca4b](https://github.com/mcp-hangar/docs/commit/47eca4b0f40751745cc4be8ff7f7be84ed0001ea))

## [1.2.76](https://github.com/mcp-hangar/docs/compare/v1.2.75...v1.2.76) (2026-11-13)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#635](https://github.com/mcp-hangar/docs/issues/635)) ([df87661](https://github.com/mcp-hangar/docs/commit/df87661d0492f9764051400449f9c726c472f438))

## [1.2.75](https://github.com/mcp-hangar/docs/compare/v1.2.74...v1.2.75) (2026-11-12)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#629](https://github.com/mcp-hangar/docs/issues/629)) ([ca73375](https://github.com/mcp-hangar/docs/commit/ca73375ca9eca1a4c6c1c9fce41044ef6b328189))
* **guides:** describe the partial backstop of a group with remote members ([#631](https://github.com/mcp-hangar/docs/issues/631)) ([3663236](https://github.com/mcp-hangar/docs/commit/3663236056c2f01b0fd60a84246f27c262b86324))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#632](https://github.com/mcp-hangar/docs/issues/632)) ([cd2416d](https://github.com/mcp-hangar/docs/commit/cd2416dd9691e79e9f5f50116e2f43b000c89105))

## [1.2.74](https://github.com/mcp-hangar/docs/compare/v1.2.73...v1.2.74) (2026-11-12)


### Changed

* **guides:** describe per-pod L7 delivery and the single-replica rolling update ([#627](https://github.com/mcp-hangar/docs/issues/627)) ([73d0973](https://github.com/mcp-hangar/docs/commit/73d0973d3709074213631be004a2adc778862483))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#626](https://github.com/mcp-hangar/docs/issues/626)) ([4171192](https://github.com/mcp-hangar/docs/commit/4171192c47e6b0d1bee78012bf17c456673432ee))

## [1.2.73](https://github.com/mcp-hangar/docs/compare/v1.2.72...v1.2.73) (2026-11-11)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#623](https://github.com/mcp-hangar/docs/issues/623)) ([7bdf26f](https://github.com/mcp-hangar/docs/commit/7bdf26fcb1723564b4bdec37195d4ce8f712fbc9))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#625](https://github.com/mcp-hangar/docs/issues/625)) ([1794343](https://github.com/mcp-hangar/docs/commit/1794343d01b4d4e451d181b43683b1853a68ea2e))

## [1.2.72](https://github.com/mcp-hangar/docs/compare/v1.2.71...v1.2.72) (2026-11-10)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#620](https://github.com/mcp-hangar/docs/issues/620)) ([1bff55c](https://github.com/mcp-hangar/docs/commit/1bff55c9230dc881e4414f6a9c837332b8bda8a3))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#621](https://github.com/mcp-hangar/docs/issues/621)) ([e7f8a15](https://github.com/mcp-hangar/docs/commit/e7f8a155a023e48c15c20b9046b44600c0647a56))

## [1.2.71](https://github.com/mcp-hangar/docs/compare/v1.2.70...v1.2.71) (2026-11-09)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#618](https://github.com/mcp-hangar/docs/issues/618)) ([b8b0189](https://github.com/mcp-hangar/docs/commit/b8b01892500a716ff4aa6646b8cfa61de26023fa))

## [1.2.70](https://github.com/mcp-hangar/docs/compare/v1.2.69...v1.2.70) (2026-11-09)


### Changed

* **guides:** drop the crd fields the operator removes ([#617](https://github.com/mcp-hangar/docs/issues/617)) ([6093a3b](https://github.com/mcp-hangar/docs/commit/6093a3b807d9f31f1ab39b5744aa9ac423f99060))
* **guides:** drop the operator image pin from the kind walkthrough ([6d773be](https://github.com/mcp-hangar/docs/commit/6d773befc6f1b1245254eea0938f0411cd0251cc)), closes [#462](https://github.com/mcp-hangar/docs/issues/462)
* **guides:** fence provider ingress in the kind walkthrough and record ci acceptance ([749246a](https://github.com/mcp-hangar/docs/commit/749246afae13d01e427646e0581260849cde4f04))
* **guides:** from an empty kind cluster to a governed deny, on one page ([bf5c8f5](https://github.com/mcp-hangar/docs/commit/bf5c8f5d8a5a378a4255a13d258d1ef700ea4cbf)), closes [#462](https://github.com/mcp-hangar/docs/issues/462)
* **reference:** regenerate the released-artifacts matrix from GHCR ([#609](https://github.com/mcp-hangar/docs/issues/609)) ([bd5e62d](https://github.com/mcp-hangar/docs/commit/bd5e62db1ad6ad600df60b6c832922696ef822d0))
* **repo:** one tagline on the docs index ([ec3a8d7](https://github.com/mcp-hangar/docs/commit/ec3a8d747c85dd1eb1556e5cb513261db191bcb4))

## [1.2.69](https://github.com/mcp-hangar/docs/compare/v1.2.68...v1.2.69) (2026-11-05)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([4b4e22b](https://github.com/mcp-hangar/docs/commit/4b4e22b2c6c3564825621ece14fdbb30349c34a7))

## [1.2.68](https://github.com/mcp-hangar/docs/compare/v1.2.67...v1.2.68) (2026-11-04)


### Changed

* **guides:** the quickstart moves your servers behind hangar before the drift demo ([244af5b](https://github.com/mcp-hangar/docs/commit/244af5be315a18e35b3d7c5d1d82de408e57ae96))

## [1.2.67](https://github.com/mcp-hangar/docs/compare/v1.2.66...v1.2.67) (2026-11-04)


### Changed

* **guides:** bring over upgrade notes for the latest release ([1f202fc](https://github.com/mcp-hangar/docs/commit/1f202fcaeb730b4bcb531df34bea85ce00b8d214))
* **reference:** document approvals.stdio_wait_seconds ([dc8055e](https://github.com/mcp-hangar/docs/commit/dc8055e633e6b6350058123ab3e409a0de7bde7e))
* **reference:** regenerate the released-artifacts matrix from GHCR ([182b83a](https://github.com/mcp-hangar/docs/commit/182b83ace0fdae56027b1ceadee7fa49f4dd3e4e))

## [1.2.66](https://github.com/mcp-hangar/docs/compare/v1.2.65...v1.2.66) (2026-11-02)


### Changed

* **architecture:** adr-029 -- keep the gate's message under the refusal line ([66f5ae6](https://github.com/mcp-hangar/docs/commit/66f5ae617a6a366c8f50cdd867d14acb982a6827))
* **repo:** the docs are not published to npm ([f94ce7a](https://github.com/mcp-hangar/docs/commit/f94ce7aafd92d1c709b8d8ee5e25ddb4713a974b)), closes [#597](https://github.com/mcp-hangar/docs/issues/597)

## [1.2.65](https://github.com/mcp-hangar/docs/compare/v1.2.64...v1.2.65) (2026-11-02)


### Changed

* **architecture:** adr-029 -- a refused caller is told which gate refused and what to do next ([e1c21f0](https://github.com/mcp-hangar/docs/commit/e1c21f0c56e0d9e681a55ae5ca05b15a5c7550da))

## [1.2.64](https://github.com/mcp-hangar/docs/compare/v1.2.63...v1.2.64) (2026-11-02)


### Changed

* **repo:** state how a green PR is merged in AGENTS.md ([#592](https://github.com/mcp-hangar/docs/issues/592)) ([0de19be](https://github.com/mcp-hangar/docs/commit/0de19be1cff90d0bcdf113207137d6b257716053))

## [1.2.63](https://github.com/mcp-hangar/docs/compare/v1.2.62...v1.2.63) (2026-11-02)


### Changed

* **repo:** add AGENTS.md for coding agents ([#589](https://github.com/mcp-hangar/docs/issues/589)) ([8c13a9d](https://github.com/mcp-hangar/docs/commit/8c13a9d23797adaf2d4e901d7f159c06773147d8))

## [1.2.62](https://github.com/mcp-hangar/docs/compare/v1.2.61...v1.2.62) (2026-10-31)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#585](https://github.com/mcp-hangar/docs/issues/585)) ([e049ab7](https://github.com/mcp-hangar/docs/commit/e049ab728fb130a380624a5402a3a865a1fa7e77))
* **guides:** groups survive a restart and reach running replicas ([#584](https://github.com/mcp-hangar/docs/issues/584)) ([7eea7a0](https://github.com/mcp-hangar/docs/commit/7eea7a08e683aa32473e06a0449281505956e440))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#587](https://github.com/mcp-hangar/docs/issues/587)) ([7bf5de6](https://github.com/mcp-hangar/docs/commit/7bf5de6d339f52ddbf902427dc2a83bd25146990))

## [1.2.61](https://github.com/mcp-hangar/docs/compare/v1.2.60...v1.2.61) (2026-10-30)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#582](https://github.com/mcp-hangar/docs/issues/582)) ([790ef6c](https://github.com/mcp-hangar/docs/commit/790ef6c298a77c40cf1e991a1738fbf451d645e7))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#583](https://github.com/mcp-hangar/docs/issues/583)) ([2cc8223](https://github.com/mcp-hangar/docs/commit/2cc82232b0d9c752e59e9bfc31a03848db282657))
* **reference:** say what a reload leaves alone ([#580](https://github.com/mcp-hangar/docs/issues/580)) ([6d87e2f](https://github.com/mcp-hangar/docs/commit/6d87e2fa92eb46ca7b8b4ad1a18b8ecaa681eab4))

## [1.2.60](https://github.com/mcp-hangar/docs/compare/v1.2.59...v1.2.60) (2026-10-30)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#577](https://github.com/mcp-hangar/docs/issues/577)) ([e18e060](https://github.com/mcp-hangar/docs/commit/e18e060631608720bcd3a75ad07244e43e2eef1e))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#579](https://github.com/mcp-hangar/docs/issues/579)) ([40781d0](https://github.com/mcp-hangar/docs/commit/40781d0ee5952a94816622bafc3ad7ad3eac3a39))

## [1.2.59](https://github.com/mcp-hangar/docs/compare/v1.2.58...v1.2.59) (2026-10-30)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#573](https://github.com/mcp-hangar/docs/issues/573)) ([f7aa297](https://github.com/mcp-hangar/docs/commit/f7aa2975952a5163845f47dc0d1acfaa1eb7bc41))
* **reference:** describe a tenant's view of a group ([#575](https://github.com/mcp-hangar/docs/issues/575)) ([ff5272f](https://github.com/mcp-hangar/docs/commit/ff5272fd7e81087b28bbdccbebe0c685c5961f3c))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#576](https://github.com/mcp-hangar/docs/issues/576)) ([b489c85](https://github.com/mcp-hangar/docs/commit/b489c8560a0ed84c8f2862e70a20a2d90a773b3f))

## [1.2.58](https://github.com/mcp-hangar/docs/compare/v1.2.57...v1.2.58) (2026-10-29)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#571](https://github.com/mcp-hangar/docs/issues/571)) ([1f45041](https://github.com/mcp-hangar/docs/commit/1f4504173caa73a9e3ff793a4dd3d195a06dae66))

## [1.2.57](https://github.com/mcp-hangar/docs/compare/v1.2.56...v1.2.57) (2026-10-27)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#568](https://github.com/mcp-hangar/docs/issues/568)) ([8b2f6d5](https://github.com/mcp-hangar/docs/commit/8b2f6d57d1dffa410225ab18c1f10f0b01eb6fe0))
* **guides:** describe discovery as of 2.34.5 ([#566](https://github.com/mcp-hangar/docs/issues/566)) ([94079f0](https://github.com/mcp-hangar/docs/commit/94079f004dd972e594900817a400066a175d4008))
* **guides:** update front door, groups and overview for 2.34.4 ([#567](https://github.com/mcp-hangar/docs/issues/567)) ([f187069](https://github.com/mcp-hangar/docs/commit/f18706998d4ec6e6333e0f03abb8430ee3895697))
* **reference:** cover the 2.34.4 and 2.34.5 discovery, group and shutdown changes ([#565](https://github.com/mcp-hangar/docs/issues/565)) ([c5cc18f](https://github.com/mcp-hangar/docs/commit/c5cc18ff465c3f50ba91ac955ca1a396c1e5b4e2))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#570](https://github.com/mcp-hangar/docs/issues/570)) ([db79613](https://github.com/mcp-hangar/docs/commit/db796138027d799b9f8558c24be1b5feab629133))

## [1.2.56](https://github.com/mcp-hangar/docs/compare/v1.2.55...v1.2.56) (2026-10-25)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#561](https://github.com/mcp-hangar/docs/issues/561)) ([c40ba0f](https://github.com/mcp-hangar/docs/commit/c40ba0fce2a81603f995642bc28d01f412c43221))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#563](https://github.com/mcp-hangar/docs/issues/563)) ([06237e7](https://github.com/mcp-hangar/docs/commit/06237e78e3921c224c337d8ad45315e292786784))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#564](https://github.com/mcp-hangar/docs/issues/564)) ([8dfa69b](https://github.com/mcp-hangar/docs/commit/8dfa69b706cb4f6444a3ef1756e0f932890d1f86))
* **reference:** why reads data/events.db for a config that names no store ([#560](https://github.com/mcp-hangar/docs/issues/560)) ([bcc152a](https://github.com/mcp-hangar/docs/commit/bcc152a798e96ce20a5519ee4886383c5784c793))

## [1.2.55](https://github.com/mcp-hangar/docs/compare/v1.2.54...v1.2.55) (2026-10-25)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#558](https://github.com/mcp-hangar/docs/issues/558)) ([5dff156](https://github.com/mcp-hangar/docs/commit/5dff15630aa50aba73eb405a71f10d30e1186970))
* **guides:** correct server lifecycle, breaker and rate-limit docs for 2.34.2 ([#547](https://github.com/mcp-hangar/docs/issues/547)) ([3aa7eec](https://github.com/mcp-hangar/docs/commit/3aa7eec49e89443910601322fc83b566cfc5a5ba))
* **guides:** correct the websocket and facade api guides ([#556](https://github.com/mcp-hangar/docs/issues/556)) ([78ecea3](https://github.com/mcp-hangar/docs/commit/78ecea332a18bef2147bc423452f2d1ceb8a9e3f))
* **guides:** update compliance export and observability docs for 2.34.2 ([#553](https://github.com/mcp-hangar/docs/issues/553)) ([2357d80](https://github.com/mcp-hangar/docs/commit/2357d809de14d5055406b77b1a8343cad8873793))
* **guides:** update digest and key pin docs for 2.34.2 ([#555](https://github.com/mcp-hangar/docs/issues/555)) ([7b1d304](https://github.com/mcp-hangar/docs/commit/7b1d3043663262f098181e152bbf48dea5942a19))
* **guides:** update discovery and interceptor docs for 2.34.2 ([#551](https://github.com/mcp-hangar/docs/issues/551)) ([ae75cf2](https://github.com/mcp-hangar/docs/commit/ae75cf2cba90551586d547c2ea108f3a05f2f600))
* **guides:** update front-door, replica and reload docs for 2.34.2 ([#552](https://github.com/mcp-hangar/docs/issues/552)) ([ae51d17](https://github.com/mcp-hangar/docs/commit/ae51d174bb4ddd6ccb1e00d4c0a315dd5567413d))
* **guides:** websocket subscription is live from accept ([#550](https://github.com/mcp-hangar/docs/issues/550)) ([41dd4ad](https://github.com/mcp-hangar/docs/commit/41dd4ad7f8d5d05ae655eec533885f95ee3a540c))
* **reference:** authentication and roles for 2.34.2 ([#541](https://github.com/mcp-hangar/docs/issues/541)) ([5a2039c](https://github.com/mcp-hangar/docs/commit/5a2039c73a0df5ab3dd73b2e4431ddd6a6ac866b))
* **reference:** configuration keys for 2.34.2 ([#549](https://github.com/mcp-hangar/docs/issues/549)) ([14466c9](https://github.com/mcp-hangar/docs/commit/14466c9a387890e987a954ea51f3fcf61599f852))
* **reference:** document the hot_loading trust keys ([#546](https://github.com/mcp-hangar/docs/issues/546)) ([da2921e](https://github.com/mcp-hangar/docs/commit/da2921e1859d66afb8075ec7cadcb47eeda2f074))
* **reference:** re-check the security audit pages against 2.34.2 ([#542](https://github.com/mcp-hangar/docs/issues/542)) ([313166d](https://github.com/mcp-hangar/docs/commit/313166df254327424b592a4e2240d5811a06d21f))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#559](https://github.com/mcp-hangar/docs/issues/559)) ([61eb942](https://github.com/mcp-hangar/docs/commit/61eb94217c714306e2fa06a2f504b323c1e9b816))
* **reference:** rest api for 2.34.2 ([#544](https://github.com/mcp-hangar/docs/issues/544)) ([c577655](https://github.com/mcp-hangar/docs/commit/c57765588c690f17d75e6c3c8484eac953e938b6))
* **reference:** server, host and command environment variables for 2.34.2 ([#545](https://github.com/mcp-hangar/docs/issues/545)) ([e9a070c](https://github.com/mcp-hangar/docs/commit/e9a070cf548c6c94c36f78c0b62785f5981f2f84))
* **reference:** tool_projection keys, pin values and tls peer identity ([#548](https://github.com/mcp-hangar/docs/issues/548)) ([2e132f8](https://github.com/mcp-hangar/docs/commit/2e132f8200821c3464f3f31ce782d8e2ffaffad4))
* **reference:** update the cli reference for 2.34.2 ([#554](https://github.com/mcp-hangar/docs/issues/554)) ([3224156](https://github.com/mcp-hangar/docs/commit/322415659a1647dfce336b2d64b194e6d207f609))
* **reference:** update the tools reference for 2.34.2 ([#543](https://github.com/mcp-hangar/docs/issues/543)) ([d4e6068](https://github.com/mcp-hangar/docs/commit/d4e60680bc375a86fd2e72b38f50a2a2cd7b4590))

## [1.2.54](https://github.com/mcp-hangar/docs/compare/v1.2.53...v1.2.54) (2026-10-25)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#534](https://github.com/mcp-hangar/docs/issues/534)) ([91a4793](https://github.com/mcp-hangar/docs/commit/91a47932d89852530747463ec2452283e54edec3))
* **guides:** bring over upgrade notes for the latest release ([#538](https://github.com/mcp-hangar/docs/issues/538)) ([800c7b9](https://github.com/mcp-hangar/docs/commit/800c7b9a17b8ede1c836279edafa72054b075bc8))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#535](https://github.com/mcp-hangar/docs/issues/535)) ([a4784e4](https://github.com/mcp-hangar/docs/commit/a4784e488324f3de3b510153b736f125c21b2ec0))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#539](https://github.com/mcp-hangar/docs/issues/539)) ([98874c5](https://github.com/mcp-hangar/docs/commit/98874c5d0009c92cec453ce69670c193b639e4fa))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#540](https://github.com/mcp-hangar/docs/issues/540)) ([90118bd](https://github.com/mcp-hangar/docs/commit/90118bd38fbd5aa06bb86668f6c7ec18ff94db3e))

## [1.2.53](https://github.com/mcp-hangar/docs/compare/v1.2.52...v1.2.53) (2026-10-22)


### Changed

* **guides:** record what genpolicy needs to generate a kbs-attested agent policy ([#532](https://github.com/mcp-hangar/docs/issues/532)) ([678c5fd](https://github.com/mcp-hangar/docs/commit/678c5fd502c20c5a187c671cda2ceb5d362df17c))

## [1.2.52](https://github.com/mcp-hangar/docs/compare/v1.2.51...v1.2.52) (2026-10-22)


### Changed

* **reference:** give a declared kbs-attested issuance its own verdict row ([#530](https://github.com/mcp-hangar/docs/issues/530)) ([218eee2](https://github.com/mcp-hangar/docs/commit/218eee245da024e549052b772c329f17c3559f9b))

## [1.2.51](https://github.com/mcp-hangar/docs/compare/v1.2.50...v1.2.51) (2026-10-21)


### Changed

* **guides:** bring the key-pin guide, the verdict limits and the upgrade guide to core 2.33.0 ([#528](https://github.com/mcp-hangar/docs/issues/528)) ([6e5db54](https://github.com/mcp-hangar/docs/commit/6e5db546b6dcc9420fe18976759709bb801fea6b))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#527](https://github.com/mcp-hangar/docs/issues/527)) ([fa458f9](https://github.com/mcp-hangar/docs/commit/fa458f97e5feb5dd98e6cbda280acf44a0952af7))

## [1.2.50](https://github.com/mcp-hangar/docs/compare/v1.2.49...v1.2.50) (2026-10-21)


### Changed

* **guides:** document spec.initData, its digests and the render dry-run (operator 0.17.34) ([#524](https://github.com/mcp-hangar/docs/issues/524)) ([55947f1](https://github.com/mcp-hangar/docs/commit/55947f1acd9afba1dec58475aefee8033cdb7f40))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#526](https://github.com/mcp-hangar/docs/issues/526)) ([e51fef4](https://github.com/mcp-hangar/docs/commit/e51fef41a545e4dfbfdeb3a7d72cbb6095a64167))

## [1.2.49](https://github.com/mcp-hangar/docs/compare/v1.2.48...v1.2.49) (2026-10-21)


### Changed

* **architecture:** adr-031 -- a kbs-attested key is bound to code identity through init-data, and the operator only carries it ([#522](https://github.com/mcp-hangar/docs/issues/522)) ([44a72e5](https://github.com/mcp-hangar/docs/commit/44a72e58efa5403601ae454b885badfd68221721))
* **architecture:** adr-031 -- mark accepted ([#523](https://github.com/mcp-hangar/docs/issues/523)) ([8387585](https://github.com/mcp-hangar/docs/commit/838758571c3588b8d8117f47b0a767226186803b))
* **guides:** add the key-pinned upstreams guide and its verdict row ([#520](https://github.com/mcp-hangar/docs/issues/520)) ([37e7945](https://github.com/mcp-hangar/docs/commit/37e7945c4b41513c7cc3a7b1fbb7c621d729f191))

## [1.2.48](https://github.com/mcp-hangar/docs/compare/v1.2.47...v1.2.48) (2026-10-21)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#518](https://github.com/mcp-hangar/docs/issues/518)) ([8235b1d](https://github.com/mcp-hangar/docs/commit/8235b1d62d68258490ddca5f5f3b3a48aadb821f))

## [1.2.47](https://github.com/mcp-hangar/docs/compare/v1.2.46...v1.2.47) (2026-10-21)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#514](https://github.com/mcp-hangar/docs/issues/514)) ([21754c6](https://github.com/mcp-hangar/docs/commit/21754c697474e01e4c31e7d215da7576e9d87a69))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#515](https://github.com/mcp-hangar/docs/issues/515)) ([2f8e40f](https://github.com/mcp-hangar/docs/commit/2f8e40f728c8b387d71517799d1037279f57c7dd))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#517](https://github.com/mcp-hangar/docs/issues/517)) ([6353b49](https://github.com/mcp-hangar/docs/commit/6353b4984b930181ada2b362b3b109531e24db76))

## [1.2.46](https://github.com/mcp-hangar/docs/compare/v1.2.45...v1.2.46) (2026-10-20)


### Changed

* **reference:** note what a key pin closes for OWASP MCP09 ([#512](https://github.com/mcp-hangar/docs/issues/512)) ([fdfcad8](https://github.com/mcp-hangar/docs/commit/fdfcad873f8408a0ab97426f5bf0e6695e61de36))

## [1.2.45](https://github.com/mcp-hangar/docs/compare/v1.2.44...v1.2.45) (2026-10-20)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#509](https://github.com/mcp-hangar/docs/issues/509)) ([99200f9](https://github.com/mcp-hangar/docs/commit/99200f95606704dad52dcc85a6b718981185b36b))
* **guides:** list runtimeClassName and the tls block in the MCPServer spec table ([#508](https://github.com/mcp-hangar/docs/issues/508)) ([0a0bb3a](https://github.com/mcp-hangar/docs/commit/0a0bb3a8a1a40a86e3f4e6e1b5cb5dc52fe5ee03))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#510](https://github.com/mcp-hangar/docs/issues/510)) ([ef52796](https://github.com/mcp-hangar/docs/commit/ef527960c3571923b0f30a76644a7e75b8c40d24))

## [1.2.44](https://github.com/mcp-hangar/docs/compare/v1.2.43...v1.2.44) (2026-10-20)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#506](https://github.com/mcp-hangar/docs/issues/506)) ([f26925e](https://github.com/mcp-hangar/docs/commit/f26925e6aa180bc23c4cfc5a4830e9b2c37a5bc1))

## [1.2.43](https://github.com/mcp-hangar/docs/compare/v1.2.42...v1.2.43) (2026-10-19)


### Changed

* **architecture:** adr-030 -- pin an upstream by its key at the connection ([#504](https://github.com/mcp-hangar/docs/issues/504)) ([7f8d3c8](https://github.com/mcp-hangar/docs/commit/7f8d3c884ed3b3abf3de304cf960256742bed409))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#501](https://github.com/mcp-hangar/docs/issues/501)) ([52691e7](https://github.com/mcp-hangar/docs/commit/52691e7812985a5a5c47610ec5321dafb4b4698c))
* **reference:** review what a verdict establishes against 2.31.0 ([#502](https://github.com/mcp-hangar/docs/issues/502)) ([1ba3941](https://github.com/mcp-hangar/docs/commit/1ba394124002c4ffc8be9fe4d0d2b820a04e1a6e))

## [1.2.42](https://github.com/mcp-hangar/docs/compare/v1.2.41...v1.2.42) (2026-10-19)


### Changed

* **architecture:** inventory every place Hangar reads or rewrites a tool result ([#497](https://github.com/mcp-hangar/docs/issues/497)) ([51a369f](https://github.com/mcp-hangar/docs/commit/51a369fedf6e1615d9f3016bc52b60b4e88bb843))
* **guides:** bring over upgrade notes for the latest release ([#496](https://github.com/mcp-hangar/docs/issues/496)) ([5966acb](https://github.com/mcp-hangar/docs/commit/5966acbf14eace1b7690e87ec0bb2299c164666d))
* **guides:** describe provider-admin by what it holds from 2.29.1 ([#494](https://github.com/mcp-hangar/docs/issues/494)) ([c47560f](https://github.com/mcp-hangar/docs/commit/c47560fde0f3f4b9b15db9a8bd74c060b1fe64bd))
* **guides:** say a fleet-wide withdraw or restore needs the admin grant ([#493](https://github.com/mcp-hangar/docs/issues/493)) ([f3b4ef1](https://github.com/mcp-hangar/docs/commit/f3b4ef1035b9e6daccfeb35c74816dd90d6dd873))
* **reference:** re-verify what a verdict establishes against 2.29.1 ([#498](https://github.com/mcp-hangar/docs/issues/498)) ([18e97e3](https://github.com/mcp-hangar/docs/commit/18e97e3c587179a1bcb992adeeed64b904286cc6))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#490](https://github.com/mcp-hangar/docs/issues/490)) ([bfe966c](https://github.com/mcp-hangar/docs/commit/bfe966c0259c724fd4b1479dd3d97bd1f7877411))
* **reference:** say add writes a secret reference, not the value ([#495](https://github.com/mcp-hangar/docs/issues/495)) ([6075d3e](https://github.com/mcp-hangar/docs/commit/6075d3ed5cc1f05ed091524f5032670f4c9848d9))

## [1.2.41](https://github.com/mcp-hangar/docs/compare/v1.2.40...v1.2.41) (2026-10-16)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#486](https://github.com/mcp-hangar/docs/issues/486)) ([06b8072](https://github.com/mcp-hangar/docs/commit/06b80722aef3f1af101105e7930da9e2b120abb5))
* **guides:** name kubernetes-operator as the role for an operator key ([#488](https://github.com/mcp-hangar/docs/issues/488)) ([7347d54](https://github.com/mcp-hangar/docs/commit/7347d540dae8a7dddf4a57631a870912abaff121))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#487](https://github.com/mcp-hangar/docs/issues/487)) ([9688fd4](https://github.com/mcp-hangar/docs/commit/9688fd477f806afc9092d5e369f0cb9156a2bbe6))

## [1.2.40](https://github.com/mcp-hangar/docs/compare/v1.2.39...v1.2.40) (2026-10-15)


### Changed

* **guides:** prepare provider network deployment acceptance ([#483](https://github.com/mcp-hangar/docs/issues/483)) ([4464921](https://github.com/mcp-hangar/docs/commit/44649214f6632efe0d42f9ce507f8693c02d7653))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#484](https://github.com/mcp-hangar/docs/issues/484)) ([bae9031](https://github.com/mcp-hangar/docs/commit/bae9031d66694812fd20156a0862c5b736bb99f9))

## [1.2.39](https://github.com/mcp-hangar/docs/compare/v1.2.38...v1.2.39) (2026-10-15)


### Changed

* **guides:** say which core role an operator that registers servers needs ([#480](https://github.com/mcp-hangar/docs/issues/480)) ([0bee84f](https://github.com/mcp-hangar/docs/commit/0bee84f88817291155b5b33c1ed874cc0caa44d9))
* **reference:** list every published chart release in the compatibility page ([#482](https://github.com/mcp-hangar/docs/issues/482)) ([45d105a](https://github.com/mcp-hangar/docs/commit/45d105a71a729684dbeb2a67623db104db67ca1e))

## [1.2.38](https://github.com/mcp-hangar/docs/compare/v1.2.37...v1.2.38) (2026-10-14)


### Changed

* **architecture:** correct the egress trust-mode rationale ([#473](https://github.com/mcp-hangar/docs/issues/473)) ([66a53d6](https://github.com/mcp-hangar/docs/commit/66a53d688d77df58b124afd1601bb04ad21c5ff7))
* **architecture:** rebuild the ADR decision register ([#475](https://github.com/mcp-hangar/docs/issues/475)) ([11742fb](https://github.com/mcp-hangar/docs/commit/11742fb2a1f10c40f13baeb4f2542c6328557518))
* **architecture:** reconcile export and task-relay history ([#474](https://github.com/mcp-hangar/docs/issues/474)) ([5d1e678](https://github.com/mcp-hangar/docs/commit/5d1e6789153de03224bc6608da795c3b93469e2b))
* **architecture:** reconcile shared invoke authorization ([#472](https://github.com/mcp-hangar/docs/issues/472)) ([d94a3af](https://github.com/mcp-hangar/docs/commit/d94a3afd9df7fc44ac120aad5f757682e1d60763))
* **guides:** bring over upgrade notes for the latest release ([#476](https://github.com/mcp-hangar/docs/issues/476)) ([d21a6c2](https://github.com/mcp-hangar/docs/commit/d21a6c23224b9532a1ffb85e1d357837c089c231))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#477](https://github.com/mcp-hangar/docs/issues/477)) ([e097ef6](https://github.com/mcp-hangar/docs/commit/e097ef6832c8018dd50d6625dfd94f871d5dc891))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#479](https://github.com/mcp-hangar/docs/issues/479)) ([20cee08](https://github.com/mcp-hangar/docs/commit/20cee0884a45c856e1779a93bd5e329d348e304b))

## [1.2.37](https://github.com/mcp-hangar/docs/compare/v1.2.36...v1.2.37) (2026-10-14)


### Changed

* **guides:** a policy on a remote target reports NotApplicable, not Enforcing ([#467](https://github.com/mcp-hangar/docs/issues/467)) ([8f4f71e](https://github.com/mcp-hangar/docs/commit/8f4f71e5931b75ce35767f35d4deab73903c9369))
* **guides:** bring over upgrade notes for the latest release ([#469](https://github.com/mcp-hangar/docs/issues/469)) ([1e261ab](https://github.com/mcp-hangar/docs/commit/1e261ab9f2dc312b80f7fa4b2b1a620e4259bdc4))
* **guides:** describe the discovery initialize fallback and spec.healthPath ([#465](https://github.com/mcp-hangar/docs/issues/465)) ([c99f0bf](https://github.com/mcp-hangar/docs/commit/c99f0bf9513b3c69f290b8e0c9def504d2f9ae3a))
* **guides:** say the core chart needs an auth mode to become Ready ([#468](https://github.com/mcp-hangar/docs/issues/468)) ([1aa56e2](https://github.com/mcp-hangar/docs/commit/1aa56e243c0188a7434672b18c913689943dafb6))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#470](https://github.com/mcp-hangar/docs/issues/470)) ([d634c70](https://github.com/mcp-hangar/docs/commit/d634c7021704259a4bd300a4ca0b7ffaa66921b7))

## [1.2.36](https://github.com/mcp-hangar/docs/compare/v1.2.35...v1.2.36) (2026-10-13)


### Changed

* **guides:** describe how operator 0.17.26 registers remote MCPServers with core ([#456](https://github.com/mcp-hangar/docs/issues/456)) ([122c028](https://github.com/mcp-hangar/docs/commit/122c028f4d388b5cf7f7b5a641376714d47ab7d7))
* **reference:** document ssrf.trusted_networks and the 2.27.0 upgrade ([#454](https://github.com/mcp-hangar/docs/issues/454)) ([64867e9](https://github.com/mcp-hangar/docs/commit/64867e95e94589d0749a932a0688961d0ce83e70))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#458](https://github.com/mcp-hangar/docs/issues/458)) ([e4fe4c4](https://github.com/mcp-hangar/docs/commit/e4fe4c4cd49fa9888cb7716a2003c9dabc620510))

## [1.2.35](https://github.com/mcp-hangar/docs/compare/v1.2.34...v1.2.35) (2026-10-13)


### Changed

* **guides:** say the admission policies are the only wildcard-egress and digest enforcement ([#450](https://github.com/mcp-hangar/docs/issues/450)) ([420930d](https://github.com/mcp-hangar/docs/commit/420930d89c51522aa0d59123da1364860a56b555))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#451](https://github.com/mcp-hangar/docs/issues/451)) ([a6ca0d7](https://github.com/mcp-hangar/docs/commit/a6ca0d7228d7e33bc7f879210eff5b5f4d037128))

## [1.2.34](https://github.com/mcp-hangar/docs/compare/v1.2.33...v1.2.34) (2026-10-12)


### Changed

* **guides:** note that the wildcard-egress ratchet needs operator 0.17.23 ([#448](https://github.com/mcp-hangar/docs/issues/448)) ([520c1eb](https://github.com/mcp-hangar/docs/commit/520c1eb3905c22a5f16922bfe9cc4753e41649ba))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#447](https://github.com/mcp-hangar/docs/issues/447)) ([45a099b](https://github.com/mcp-hangar/docs/commit/45a099b569cee6d1aaf6b89a2ec3bb5339bb04d1))

## [1.2.33](https://github.com/mcp-hangar/docs/compare/v1.2.32...v1.2.33) (2026-10-12)


### Changed

* **guides:** describe the operator's admission policies for wildcard egress and image digests ([#445](https://github.com/mcp-hangar/docs/issues/445)) ([c4f4038](https://github.com/mcp-hangar/docs/commit/c4f403813c5e0b0654494a97ae704763a9277aea))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#444](https://github.com/mcp-hangar/docs/issues/444)) ([8c3586f](https://github.com/mcp-hangar/docs/commit/8c3586f8f6f5bcc9357aef2e3aa7df8157dccbe8))

## [1.2.32](https://github.com/mcp-hangar/docs/compare/v1.2.31...v1.2.32) (2026-10-12)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#436](https://github.com/mcp-hangar/docs/issues/436)) ([58ac812](https://github.com/mcp-hangar/docs/commit/58ac812d5b039ba2b4b079b7f8cee4441bdbd4ce))
* **guides:** document container-mode servers as a Deployment for operator 0.17.21 ([#442](https://github.com/mcp-hangar/docs/issues/442)) ([6930ea1](https://github.com/mcp-hangar/docs/commit/6930ea1dff4c37f77132599ff35c4179b5f5f39c))
* **guides:** NodeLocal DNS on Cilium, the DNS deny, SSA and delete semantics for operator 0.17.20 and core 2.26.0 ([#440](https://github.com/mcp-hangar/docs/issues/440)) ([e22d12f](https://github.com/mcp-hangar/docs/commit/e22d12f675eb064f2b163fb7dcd90955920abd86))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#435](https://github.com/mcp-hangar/docs/issues/435)) ([052abb8](https://github.com/mcp-hangar/docs/commit/052abb8f423756219944bd1d2a5b95a513a1be27))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#438](https://github.com/mcp-hangar/docs/issues/438)) ([5861f07](https://github.com/mcp-hangar/docs/commit/5861f07b6cd040117839cc5a834fa969baa71151))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#441](https://github.com/mcp-hangar/docs/issues/441)) ([08e166b](https://github.com/mcp-hangar/docs/commit/08e166ba02518498eb34ddfb89c9dddff04761cc))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#443](https://github.com/mcp-hangar/docs/issues/443)) ([004cfbe](https://github.com/mcp-hangar/docs/commit/004cfbeb17c7a8d62752eb9d70856c53f56694ff))

## [1.2.31](https://github.com/mcp-hangar/docs/compare/v1.2.30...v1.2.31) (2026-10-11)


### Changed

* **kubernetes:** describe operator 0.17.12 to 0.17.18 behaviour ([#434](https://github.com/mcp-hangar/docs/issues/434)) ([c8a1efe](https://github.com/mcp-hangar/docs/commit/c8a1efefb8d70ac0bdff2739fd64b1ea9c835c97))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#432](https://github.com/mcp-hangar/docs/issues/432)) ([e5d0e27](https://github.com/mcp-hangar/docs/commit/e5d0e27d6689eab9669b92c36fb7883b729464ed))

## [1.2.30](https://github.com/mcp-hangar/docs/compare/v1.2.29...v1.2.30) (2026-10-10)


### Changed

* **architecture:** say which CR rules the apiserver enforces and which need the webhook ([#430](https://github.com/mcp-hangar/docs/issues/430)) ([f2b86c9](https://github.com/mcp-hangar/docs/commit/f2b86c902103de5d6b2a12d7e9b672d4e3b8bead))

## [1.2.29](https://github.com/mcp-hangar/docs/compare/v1.2.28...v1.2.29) (2026-10-10)


### Changed

* **guides:** document operator 0.17.10 secure metrics and on/off replicas ([#427](https://github.com/mcp-hangar/docs/issues/427)) ([0170a47](https://github.com/mcp-hangar/docs/commit/0170a47282fc909f54c2b5a073e9fd7ed09b140d))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#429](https://github.com/mcp-hangar/docs/issues/429)) ([12b687a](https://github.com/mcp-hangar/docs/commit/12b687aaa05c377d6f752a2290421b1b03a0fc82))

## [1.2.28](https://github.com/mcp-hangar/docs/compare/v1.2.27...v1.2.28) (2026-10-10)


### Changed

* **guides:** document operator 0.17.7 Cilium detection and namespace label watch ([#424](https://github.com/mcp-hangar/docs/issues/424)) ([96c6be9](https://github.com/mcp-hangar/docs/commit/96c6be96a32c3bb5f2e20d8e820600d49d102bf2))
* **guides:** document operator 0.17.8 and 0.17.9 RBAC, DNS and core-call changes ([#426](https://github.com/mcp-hangar/docs/issues/426)) ([b2d2973](https://github.com/mcp-hangar/docs/commit/b2d297322c85e328db89611f5fea375b676ca594))

## [1.2.27](https://github.com/mcp-hangar/docs/compare/v1.2.26...v1.2.27) (2026-10-09)


### Changed

* **guides:** document operator 0.17.6 validation and enforcement-status changes ([#421](https://github.com/mcp-hangar/docs/issues/421)) ([24e4afd](https://github.com/mcp-hangar/docs/commit/24e4afdbbe1feb3edd7c0a0523bbf436281618fc))

## [1.2.26](https://github.com/mcp-hangar/docs/compare/v1.2.25...v1.2.26) (2026-10-09)


### Changed

* **guides:** document operator 0.17.5 egress, discovery and pod changes ([#418](https://github.com/mcp-hangar/docs/issues/418)) ([7b45f26](https://github.com/mcp-hangar/docs/commit/7b45f260d0451afca95c9796e53519944e152732))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#419](https://github.com/mcp-hangar/docs/issues/419)) ([028a6f3](https://github.com/mcp-hangar/docs/commit/028a6f390a01b00aa35e5e55aef387e0e8388d55))

## [1.2.25](https://github.com/mcp-hangar/docs/compare/v1.2.24...v1.2.25) (2026-10-06)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#415](https://github.com/mcp-hangar/docs/issues/415)) ([aa91d05](https://github.com/mcp-hangar/docs/commit/aa91d05feda34752f23f0fed30cdc61cc3a16c33))
* **reference:** document the 2.25.0 policy, auth, approval, pin and config-path changes ([#413](https://github.com/mcp-hangar/docs/issues/413)) ([c157d71](https://github.com/mcp-hangar/docs/commit/c157d717ddc490279fe92887587941c5fe98b9ef))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#416](https://github.com/mcp-hangar/docs/issues/416)) ([f3fb490](https://github.com/mcp-hangar/docs/commit/f3fb4904674eb6092315c8592b57d8d8aabf34a3))

## [1.2.24](https://github.com/mcp-hangar/docs/compare/v1.2.23...v1.2.24) (2026-10-06)


### Changed

* **guides:** send spans to Langfuse over OTLP, and fail closed on SIEM export ([#412](https://github.com/mcp-hangar/docs/issues/412)) ([59bc36c](https://github.com/mcp-hangar/docs/commit/59bc36c85a01e212a70bb37353dadc520b9b2b6e))

## [1.2.23](https://github.com/mcp-hangar/docs/compare/v1.2.22...v1.2.23) (2026-10-05)


### Changed

* **guides:** state the quickstart's duration the way the site does ([#410](https://github.com/mcp-hangar/docs/issues/410)) ([2160de8](https://github.com/mcp-hangar/docs/commit/2160de83759be03645fba2396fa68ce575f61496))

## [1.2.22](https://github.com/mcp-hangar/docs/compare/v1.2.21...v1.2.22) (2026-10-04)


### Changed

* **architecture:** verify the architecture pages against 2.24.0 ([#407](https://github.com/mcp-hangar/docs/issues/407)) ([f43ca9e](https://github.com/mcp-hangar/docs/commit/f43ca9e76608f6313b476455c462f4212446f628))
* **guides:** correct the startupTimeout and PrometheusRule notes ([#396](https://github.com/mcp-hangar/docs/issues/396)) ([fc802c8](https://github.com/mcp-hangar/docs/commit/fc802c8e03d5295a83559ddf32f0814071ab0eaa))
* **guides:** re-run cookbook 18-21 against 2.24.0 ([#400](https://github.com/mcp-hangar/docs/issues/400)) ([d74d06d](https://github.com/mcp-hangar/docs/commit/d74d06d5d831dcfff023e429333910ace177addb))
* **guides:** re-run cookbook 22-25 against 2.24.0 ([#402](https://github.com/mcp-hangar/docs/issues/402)) ([0abd0ff](https://github.com/mcp-hangar/docs/commit/0abd0ffc7a4dcb9021f947a8848dd83367c38b76))
* **guides:** re-verify the governance guides against 2.24.0 ([#394](https://github.com/mcp-hangar/docs/issues/394)) ([724cda6](https://github.com/mcp-hangar/docs/commit/724cda6bb916191a458f49220d1a630198beec2b))
* **guides:** record what cookbook 04 and 05 failover and balancing print ([#403](https://github.com/mcp-hangar/docs/issues/403)) ([1132b60](https://github.com/mcp-hangar/docs/commit/1132b6033b86ff7b8f6c96278023326adca6a846))
* **guides:** run cookbook 02 and 03 drills on one background gateway ([#401](https://github.com/mcp-hangar/docs/issues/401)) ([4d6ffde](https://github.com/mcp-hangar/docs/commit/4d6ffde3f59b3f6cc07cac63976f5036786dc68a))
* **guides:** verify cookbook 01 and 06-08 against 2.24.0 ([#399](https://github.com/mcp-hangar/docs/issues/399)) ([c4e194e](https://github.com/mcp-hangar/docs/commit/c4e194edc51edfe08ae09ffb92b36623156c7e66))
* **guides:** verify cookbook recipes 09-17 against 2.24.0 ([#398](https://github.com/mcp-hangar/docs/issues/398)) ([202f94f](https://github.com/mcp-hangar/docs/commit/202f94f4db3dc4bf476e249d1da2c3dbf24ced44))
* **guides:** verify getting-started pages against 2.24.0 ([#388](https://github.com/mcp-hangar/docs/issues/388)) ([bf2b2d8](https://github.com/mcp-hangar/docs/commit/bf2b2d887a617a25527ca60ec34a82d723a411b1))
* **guides:** verify six guides against 2.24.0 ([#397](https://github.com/mcp-hangar/docs/issues/397)) ([9d1767b](https://github.com/mcp-hangar/docs/commit/9d1767b0e66d26e268b50b6fd23f300f1ba746bb))
* **guides:** verify the alert and release runbooks against 2.24.0 ([#404](https://github.com/mcp-hangar/docs/issues/404)) ([7442524](https://github.com/mcp-hangar/docs/commit/74425245c8bc0af21d38fdbb60264884500a4650))
* **guides:** verify the deployment and fleet guides against 2.24.0 ([#395](https://github.com/mcp-hangar/docs/issues/395)) ([96d6988](https://github.com/mcp-hangar/docs/commit/96d6988f0632524ce21f0d04ffc99edf8bb3803c))
* **guides:** verify tracing diagnosis and OTel integrations against 2.24.0 ([#405](https://github.com/mcp-hangar/docs/issues/405)) ([4428b52](https://github.com/mcp-hangar/docs/commit/4428b52ea21b23889263de5fc65b979d8040e769))
* **reference:** verify security and compliance pages against 2.24.0 ([#406](https://github.com/mcp-hangar/docs/issues/406)) ([7939742](https://github.com/mcp-hangar/docs/commit/79397426d383eb6262787132365ac840d4541edd))
* **reference:** verify the CLI and hot-reload pages against 2.24.0 ([#389](https://github.com/mcp-hangar/docs/issues/389)) ([fe94fac](https://github.com/mcp-hangar/docs/commit/fe94fac11c75740a0347d3381369697b181b63f5))
* **reference:** verify the configuration reference against 2.24.0 ([#390](https://github.com/mcp-hangar/docs/issues/390)) ([fa3c7b4](https://github.com/mcp-hangar/docs/commit/fa3c7b40e54dfbaf7bc9a96eaeb7e82198085e3d))
* **reference:** verify the MCP tools reference against 2.24.0 ([#391](https://github.com/mcp-hangar/docs/issues/391)) ([48f77d0](https://github.com/mcp-hangar/docs/commit/48f77d08b9db48810d95979b982dc9769b82125f))
* **reference:** verify the REST API pages against 2.24.0 ([#392](https://github.com/mcp-hangar/docs/issues/392)) ([b8914c4](https://github.com/mcp-hangar/docs/commit/b8914c4ce8cba58f41d9ac87bc8188494b7d3cc4))
* **repo:** stop sending readers to the stale branch protection script ([#409](https://github.com/mcp-hangar/docs/issues/409)) ([37c3ccc](https://github.com/mcp-hangar/docs/commit/37c3ccc07564729c7056ec131721706f0dda9c0d))
* **repo:** verify the contributor pages against the live repo settings ([#408](https://github.com/mcp-hangar/docs/issues/408)) ([89b30e8](https://github.com/mcp-hangar/docs/commit/89b30e8c221ef8ef3743527390a91a211ed391e1))

## [1.2.21](https://github.com/mcp-hangar/docs/compare/v1.2.20...v1.2.21) (2026-10-04)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#384](https://github.com/mcp-hangar/docs/issues/384)) ([3557584](https://github.com/mcp-hangar/docs/commit/3557584d61fec271a77aecdb8f3a61475dfad3da))
* **reference:** re-verify what a verdict establishes against 2.24.0 ([#386](https://github.com/mcp-hangar/docs/issues/386)) ([0f66263](https://github.com/mcp-hangar/docs/commit/0f66263d6c2b357e639675ed4594857741451c72))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#385](https://github.com/mcp-hangar/docs/issues/385)) ([4787427](https://github.com/mcp-hangar/docs/commit/47874273dc0af81306844c1c89b508c6273bb875))

## [1.2.20](https://github.com/mcp-hangar/docs/compare/v1.2.19...v1.2.20) (2026-09-26)


### Changed

* **architecture:** adr-029 -- scope the logical-target rule to call spans and correct the retry claim ([#381](https://github.com/mcp-hangar/docs/issues/381)) ([30d4012](https://github.com/mcp-hangar/docs/commit/30d4012a53e7f9e97761248566b9bec4a1a573f0))
* **guides:** trace target selection and l7 verdicts in the tracing runbook ([#383](https://github.com/mcp-hangar/docs/issues/383)) ([619f657](https://github.com/mcp-hangar/docs/commit/619f657834d6e391011163b58044f6f71645aca6))

## [1.2.19](https://github.com/mcp-hangar/docs/compare/v1.2.18...v1.2.19) (2026-09-26)


### Changed

* **guides:** add a tracing diagnosis runbook and the effective telemetry contract ([#380](https://github.com/mcp-hangar/docs/issues/380)) ([01dc5b0](https://github.com/mcp-hangar/docs/commit/01dc5b0f1011de99a30f3c5dd9c9309446ae987b))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#378](https://github.com/mcp-hangar/docs/issues/378)) ([f390840](https://github.com/mcp-hangar/docs/commit/f390840c883f17edb21f17224e97e0586ee558d5))

## [1.2.18](https://github.com/mcp-hangar/docs/compare/v1.2.17...v1.2.18) (2026-09-24)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#376](https://github.com/mcp-hangar/docs/issues/376)) ([75823f9](https://github.com/mcp-hangar/docs/commit/75823f9b73b9965df34b1b7be9ce4a007e1d5024))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#375](https://github.com/mcp-hangar/docs/issues/375)) ([3e7578a](https://github.com/mcp-hangar/docs/commit/3e7578af2faf352ae74675d31340e9640066c08b))

## [1.2.17](https://github.com/mcp-hangar/docs/compare/v1.2.16...v1.2.17) (2026-09-24)


### Changed

* **guides:** say a group's breaker and rotation are per replica ([#373](https://github.com/mcp-hangar/docs/issues/373)) ([8942f15](https://github.com/mcp-hangar/docs/commit/8942f15c5e42b7a57760aa537c731fe983e93773))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#372](https://github.com/mcp-hangar/docs/issues/372)) ([37de1d7](https://github.com/mcp-hangar/docs/commit/37de1d768a50cf8c62a56df8429fb2ff02953971))

## [1.2.16](https://github.com/mcp-hangar/docs/compare/v1.2.15...v1.2.16) (2026-09-23)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#370](https://github.com/mcp-hangar/docs/issues/370)) ([a703eb7](https://github.com/mcp-hangar/docs/commit/a703eb70ff6511b13b553589a918c0a3c189abc4))
* **guides:** say when a pushed L7 policy survives a gateway restart ([#369](https://github.com/mcp-hangar/docs/issues/369)) ([44dbd37](https://github.com/mcp-hangar/docs/commit/44dbd3749909b365666ff1d909c950dee772366c))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#368](https://github.com/mcp-hangar/docs/issues/368)) ([0103b5b](https://github.com/mcp-hangar/docs/commit/0103b5b228ce32b07637c87175682254288de272))

## [1.2.15](https://github.com/mcp-hangar/docs/compare/v1.2.14...v1.2.15) (2026-09-22)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#365](https://github.com/mcp-hangar/docs/issues/365)) ([cf38998](https://github.com/mcp-hangar/docs/commit/cf38998d06419fb6f0741502110748aa7395a12f))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#364](https://github.com/mcp-hangar/docs/issues/364)) ([caa7f94](https://github.com/mcp-hangar/docs/commit/caa7f941b3f02a3c5b50f9324dbfd310bdd63158))
* **security:** re-read VERDICT_LIMITS against 2.22.0 and say where a refusal is recorded ([#366](https://github.com/mcp-hangar/docs/issues/366)) ([de2ae26](https://github.com/mcp-hangar/docs/commit/de2ae26cecf063efc90e4562c8bec315ffb54521))

## [1.2.14](https://github.com/mcp-hangar/docs/compare/v1.2.13...v1.2.14) (2026-09-21)


### Changed

* **guides:** the egress guide claimed NodeLocal DNSCache was covered; it is not ([#360](https://github.com/mcp-hangar/docs/issues/360)) ([c114747](https://github.com/mcp-hangar/docs/commit/c1147472afc6a46c02f127dfb80bcb71817dd384))
* **reference:** add the 2.19, 2.20 and 2.21 rows to the compatibility matrix ([#363](https://github.com/mcp-hangar/docs/issues/363)) ([ddee0d4](https://github.com/mcp-hangar/docs/commit/ddee0d4b57ae12fe2c4fe7237e29d8f218bb7f44))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#362](https://github.com/mcp-hangar/docs/issues/362)) ([c62feed](https://github.com/mcp-hangar/docs/commit/c62feedafd515caf8cc03ca81188cdbb0280a5c5))

## [1.2.13](https://github.com/mcp-hangar/docs/compare/v1.2.12...v1.2.13) (2026-09-20)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#358](https://github.com/mcp-hangar/docs/issues/358)) ([c00078d](https://github.com/mcp-hangar/docs/commit/c00078dc1c28aef8de67eaf592fda6721eddac25))

## [1.2.12](https://github.com/mcp-hangar/docs/compare/v1.2.11...v1.2.12) (2026-09-20)


### Changed

* **architecture:** add ADR-029 on the trace enrichment boundary and decision vocabulary ([#356](https://github.com/mcp-hangar/docs/issues/356)) ([d55086a](https://github.com/mcp-hangar/docs/commit/d55086aa4f1408111444080e6df470bee23c28c9))

## [1.2.11](https://github.com/mcp-hangar/docs/compare/v1.2.10...v1.2.11) (2026-09-19)


### Changed

* **guides:** the group breaker is fed by health checks, and does not reject calls ([#354](https://github.com/mcp-hangar/docs/issues/354)) ([4ba1910](https://github.com/mcp-hangar/docs/commit/4ba1910b2c7fe957c94465cf0f5b96f60d9a8646)), closes [#345](https://github.com/mcp-hangar/docs/issues/345)

## [1.2.10](https://github.com/mcp-hangar/docs/compare/v1.2.9...v1.2.10) (2026-09-18)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#352](https://github.com/mcp-hangar/docs/issues/352)) ([64f3a8e](https://github.com/mcp-hangar/docs/commit/64f3a8e77b74639a16644cee28dd71223cb7fa76))

## [1.2.9](https://github.com/mcp-hangar/docs/compare/v1.2.8...v1.2.9) (2026-09-17)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#350](https://github.com/mcp-hangar/docs/issues/350)) ([a791ba9](https://github.com/mcp-hangar/docs/commit/a791ba9ddbf4aab1d63767ff43cc7dc455264f7b))

## [1.2.8](https://github.com/mcp-hangar/docs/compare/v1.2.7...v1.2.8) (2026-09-17)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#348](https://github.com/mcp-hangar/docs/issues/348)) ([2cfc858](https://github.com/mcp-hangar/docs/commit/2cfc85880861ebaba1834affa1fd1945bf1c6286))

## [1.2.7](https://github.com/mcp-hangar/docs/compare/v1.2.6...v1.2.7) (2026-09-17)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#346](https://github.com/mcp-hangar/docs/issues/346)) ([dcb864c](https://github.com/mcp-hangar/docs/commit/dcb864cbc05b38f9f01514383d5453ded42f9bda))

## [1.2.6](https://github.com/mcp-hangar/docs/compare/v1.2.5...v1.2.6) (2026-09-16)


### Fixed

* **ci:** keep the upgrade-guide sync from failing check_config on removed-key examples ([#342](https://github.com/mcp-hangar/docs/issues/342)) ([ae2d141](https://github.com/mcp-hangar/docs/commit/ae2d141d86b691c7772d940af59ade0e92defa08)), closes [#340](https://github.com/mcp-hangar/docs/issues/340)


### Changed

* **guides:** an open group circuit refuses a call only when no member is in rotation ([#344](https://github.com/mcp-hangar/docs/issues/344)) ([87a7c73](https://github.com/mcp-hangar/docs/commit/87a7c73328ecf47e29e92ef28c195c45719e5c31))

## [1.2.5](https://github.com/mcp-hangar/docs/compare/v1.2.4...v1.2.5) (2026-09-16)


### Changed

* **architecture:** accept adr-026, which shipped in 2.18.0 ([#331](https://github.com/mcp-hangar/docs/issues/331)) ([b830ffc](https://github.com/mcp-hangar/docs/commit/b830ffcfb9e558848b1c3e3d6f8147dcfa0232f0))
* **architecture:** adr-027 -- egress is a trust mode, not a preset of the front door ([#329](https://github.com/mcp-hangar/docs/issues/329)) ([09f6ffa](https://github.com/mcp-hangar/docs/commit/09f6ffa3c32f8e1be8af544df8193f9486f4655b))
* **architecture:** adr-028 -- on a front door, the tool-access policy is the invoke gate ([#332](https://github.com/mcp-hangar/docs/issues/332)) ([92c4508](https://github.com/mcp-hangar/docs/commit/92c450881b235fb0695717c7f9a141683c9d5a40))
* **guides:** an unrecognised tool_access.mode refuses to start ([#328](https://github.com/mcp-hangar/docs/issues/328)) ([e4c24f7](https://github.com/mcp-hangar/docs/commit/e4c24f762bede89d8eb9acd02cc7b0a2c33a8f65))
* **guides:** document dead servers, group circuit metrics and projection metrics ([#334](https://github.com/mcp-hangar/docs/issues/334)) ([7175029](https://github.com/mcp-hangar/docs/commit/7175029f8e3a91ec0a811ba2f66d64ef2a42bef6))
* **guides:** update the facade API guide for governed invoke, workers and coordination ([#338](https://github.com/mcp-hangar/docs/issues/338)) ([313e51d](https://github.com/mcp-hangar/docs/commit/313e51d4e536607b35880617974caf3fce2da525)), closes [#337](https://github.com/mcp-hangar/docs/issues/337)
* **reference:** hangar_status and hangar_health describe one replica, not the fleet ([#333](https://github.com/mcp-hangar/docs/issues/333)) ([8450ae3](https://github.com/mcp-hangar/docs/commit/8450ae34bf0ad31280ee16c6fcb38104999e192e))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#336](https://github.com/mcp-hangar/docs/issues/336)) ([ce86552](https://github.com/mcp-hangar/docs/commit/ce86552411a3dbc61651c5023cb60540b3157efb))
* **repo:** make validate pass on 2.20 ([#339](https://github.com/mcp-hangar/docs/issues/339)) ([0faaefc](https://github.com/mcp-hangar/docs/commit/0faaefcfd71255d9a41a1e4af955874e30eb557e))

## [1.2.4](https://github.com/mcp-hangar/docs/compare/v1.2.3...v1.2.4) (2026-09-12)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#326](https://github.com/mcp-hangar/docs/issues/326)) ([d63279b](https://github.com/mcp-hangar/docs/commit/d63279b6d4a2eefcc9bf0d7808b26256da89fd05))

## [1.2.3](https://github.com/mcp-hangar/docs/compare/v1.2.2...v1.2.3) (2026-09-12)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#324](https://github.com/mcp-hangar/docs/issues/324)) ([13d04fe](https://github.com/mcp-hangar/docs/commit/13d04fec239ff87e7415a43b4034249cf50fc5af))
* **guides:** the audit switch discards records, it does not log them ([#323](https://github.com/mcp-hangar/docs/issues/323)) ([48f84bc](https://github.com/mcp-hangar/docs/commit/48f84bcfe2c83a016ab140a95f8cce9cc595a9d3))

## [1.2.2](https://github.com/mcp-hangar/docs/compare/v1.2.1...v1.2.2) (2026-09-12)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#322](https://github.com/mcp-hangar/docs/issues/322)) ([ad692a9](https://github.com/mcp-hangar/docs/commit/ad692a9b96e6cfa1d6e428f3a7edc141bb276fda))
* **guides:** stop documenting four metrics nothing emits ([#319](https://github.com/mcp-hangar/docs/issues/319)) ([a2539d3](https://github.com/mcp-hangar/docs/commit/a2539d34c46017c5eb9b15f9a18e4c444d22a26d))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#321](https://github.com/mcp-hangar/docs/issues/321)) ([06d4188](https://github.com/mcp-hangar/docs/commit/06d4188c2134767eae2fa7e4607ca54a15be88f7))

## [1.2.1](https://github.com/mcp-hangar/docs/compare/v1.2.0...v1.2.1) (2026-09-09)


### Changed

* **ci:** describe the board automation that exists ([#312](https://github.com/mcp-hangar/docs/issues/312)) ([ad426b4](https://github.com/mcp-hangar/docs/commit/ad426b4b6dfe342623579165ef76560732558c8f))
* **ci:** record that In Review is driven now ([#315](https://github.com/mcp-hangar/docs/issues/315)) ([0b6d331](https://github.com/mcp-hangar/docs/commit/0b6d331410075dc23c592c4317b6a401df2b7aa8))

## [1.2.0](https://github.com/mcp-hangar/docs/compare/v1.1.47...v1.2.0) (2026-09-09)


### Added

* **ci:** close the two gate blind spots that cost us today ([#308](https://github.com/mcp-hangar/docs/issues/308)) ([aaa1596](https://github.com/mcp-hangar/docs/commit/aaa15960ccda52cfa5b1138ff9b413f69a7d0653))


### Fixed

* **guides:** make the quickstart's deny something a reader can observe ([#307](https://github.com/mcp-hangar/docs/issues/307)) ([3b61944](https://github.com/mcp-hangar/docs/commit/3b6194409d0820528138f2f485b296aa9b3043fa))
* **reference:** document the permission L7 policy routes actually require ([#305](https://github.com/mcp-hangar/docs/issues/305)) ([c138202](https://github.com/mcp-hangar/docs/commit/c138202cd186344dd8d0d824c4b695a47404a499))
* **release:** carry the compatibility matrix through 2.18.x ([#306](https://github.com/mcp-hangar/docs/issues/306)) ([e1961cb](https://github.com/mcp-hangar/docs/commit/e1961cb31a2644ac34696d2f2d4ae2fa9dac0666))


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#303](https://github.com/mcp-hangar/docs/issues/303)) ([e76349f](https://github.com/mcp-hangar/docs/commit/e76349fbc73c1423b9a35ba338b09b6e468c0faa))

## [1.1.47](https://github.com/mcp-hangar/docs/compare/v1.1.46...v1.1.47) (2026-09-03)


### Changed

* **reference:** re-verify the verdict limits against 2.18.0, and add the pin check ([#301](https://github.com/mcp-hangar/docs/issues/301)) ([39d55b3](https://github.com/mcp-hangar/docs/commit/39d55b3b4ae4be4300223797ea1617597d332314))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#300](https://github.com/mcp-hangar/docs/issues/300)) ([15b5635](https://github.com/mcp-hangar/docs/commit/15b5635f54e05ab225f427e5c823e1ee0236f0d5))

## [1.1.46](https://github.com/mcp-hangar/docs/compare/v1.1.45...v1.1.46) (2026-09-03)


### Changed

* **architecture:** adr-025 -- a header selector must not match a header nobody validated ([#285](https://github.com/mcp-hangar/docs/issues/285)) ([e6069b4](https://github.com/mcp-hangar/docs/commit/e6069b4c08f1ef179cdc3671a398e965cc92843b))
* **architecture:** adr-026 -- stdio is an authenticated transport ([#297](https://github.com/mcp-hangar/docs/issues/297)) ([7bbe064](https://github.com/mcp-hangar/docs/commit/7bbe0643116ffae3afa462d4abe8abc213fd4da6))
* **guides:** make the quickstart end in a deny, and document pin and auth.stdio ([#298](https://github.com/mcp-hangar/docs/issues/298)) ([bcd1f7c](https://github.com/mcp-hangar/docs/commit/bcd1f7c8911f2e33ed7faaff9cd868cfb07d145f))
* **guides:** one page saying what each verdict establishes ([#289](https://github.com/mcp-hangar/docs/issues/289)) ([3ae9654](https://github.com/mcp-hangar/docs/commit/3ae96543cafe2fe526dfff1f66dada864cbbf38c)), closes [#287](https://github.com/mcp-hangar/docs/issues/287)
* **guides:** the Mcp-Param-* validation boundary, and how to close it ([#288](https://github.com/mcp-hangar/docs/issues/288)) ([0e57556](https://github.com/mcp-hangar/docs/commit/0e57556509a2018d4e1c679692b1f620f211c726)), closes [#269](https://github.com/mcp-hangar/docs/issues/269)
* **guides:** the verdict-limits page reads for 2.16.0 ([#290](https://github.com/mcp-hangar/docs/issues/290)) ([2d76120](https://github.com/mcp-hangar/docs/commit/2d76120ca8b4711402212b42240aeeaabaeba7c0))
* **guides:** upgrade notes for 2.16.0 ([#291](https://github.com/mcp-hangar/docs/issues/291)) ([de0cf87](https://github.com/mcp-hangar/docs/commit/de0cf876f15836c0df445d4f00baba771576c9d4))
* **guides:** upgrade notes for 2.17.0 ([#293](https://github.com/mcp-hangar/docs/issues/293)) ([f959075](https://github.com/mcp-hangar/docs/commit/f959075c905cd5884816c564c6dc29aa23e823cd))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#292](https://github.com/mcp-hangar/docs/issues/292)) ([34e4a96](https://github.com/mcp-hangar/docs/commit/34e4a96684ff9e5f1271bf75ff10f7651f634059))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#294](https://github.com/mcp-hangar/docs/issues/294)) ([d317b05](https://github.com/mcp-hangar/docs/commit/d317b051e3e33b7ca0c4d276a19806ab9d2ba7cf))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#296](https://github.com/mcp-hangar/docs/issues/296)) ([28e6c3a](https://github.com/mcp-hangar/docs/commit/28e6c3a2f020f386d29bfce0af6cdbf28034be9a))
* upgrade notes for 2.17.1, and correct three claims it changes ([#295](https://github.com/mcp-hangar/docs/issues/295)) ([e7ff5d6](https://github.com/mcp-hangar/docs/commit/e7ff5d646d9be2eb89361feeab76a8824227149a))

## [1.1.45](https://github.com/mcp-hangar/docs/compare/v1.1.44...v1.1.45) (2026-08-28)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#284](https://github.com/mcp-hangar/docs/issues/284)) ([ad5cc1a](https://github.com/mcp-hangar/docs/commit/ad5cc1a1de03d853e4cbfbc4dba308d3c97757e7))
* **reference:** upgrade guide for 2.15.0 ([#282](https://github.com/mcp-hangar/docs/issues/282)) ([ca025f4](https://github.com/mcp-hangar/docs/commit/ca025f4b469377f01d750a592455667bcfabc24d))

## [1.1.44](https://github.com/mcp-hangar/docs/compare/v1.1.43...v1.1.44) (2026-08-28)


### Changed

* **guides:** link the containers guide to the official-servers page ([#281](https://github.com/mcp-hangar/docs/issues/281)) ([5908e15](https://github.com/mcp-hangar/docs/commit/5908e15b9fbf37439f7d6de39b95327b3d2929f6))
* **guides:** one canonical page for the official servers ([#279](https://github.com/mcp-hangar/docs/issues/279)) ([1b19166](https://github.com/mcp-hangar/docs/commit/1b191669c914ee6332c37a41cdce2786f4ab9f4f))
* **guides:** the containers guide uses the official images ([#278](https://github.com/mcp-hangar/docs/issues/278)) ([ed13ecc](https://github.com/mcp-hangar/docs/commit/ed13eccc6369f2866c979faf00efa8f027bf998b))

## [1.1.43](https://github.com/mcp-hangar/docs/compare/v1.1.42...v1.1.43) (2026-08-24)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#275](https://github.com/mcp-hangar/docs/issues/275)) ([317ba53](https://github.com/mcp-hangar/docs/commit/317ba53890aa3c8b305f2119933d05071fd086c3))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#277](https://github.com/mcp-hangar/docs/issues/277)) ([b8520ec](https://github.com/mcp-hangar/docs/commit/b8520ec7456e8dc9c728cd8dcaa1ef5683a96fd4))

## [1.1.42](https://github.com/mcp-hangar/docs/compare/v1.1.41...v1.1.42) (2026-08-24)


### Changed

* approval_list does not work for prompts or resources ([#263](https://github.com/mcp-hangar/docs/issues/263)) ([5ce5ac6](https://github.com/mcp-hangar/docs/commit/5ce5ac6d860bd3374a4ea77284396c66db4577c4))
* **architecture:** ADR-024 -- a human hold belongs on a tool call, not a fetch ([#266](https://github.com/mcp-hangar/docs/issues/266)) ([85fa971](https://github.com/mcp-hangar/docs/commit/85fa971c140d63e0f7274d2026fd00e68201256c))
* **guides:** bring over upgrade notes for the latest release ([#273](https://github.com/mcp-hangar/docs/issues/273)) ([7c18ab5](https://github.com/mcp-hangar/docs/commit/7c18ab5c3e4b6de5f772c7c3379c84d424a05b98))
* **guides:** document header exposure and the x-mcp-header controls ([#272](https://github.com/mcp-hangar/docs/issues/272)) ([d5babca](https://github.com/mcp-hangar/docs/commit/d5babca21e9a7e565e4f0782777411f6201d176a)), closes [#271](https://github.com/mcp-hangar/docs/issues/271)
* **guides:** upgrade note for 2.13.1 ([#268](https://github.com/mcp-hangar/docs/issues/268)) ([d62f48e](https://github.com/mcp-hangar/docs/commit/d62f48e10e2a791019789377044c6840b6da40ef))
* **reference:** document the access: and ui_resources: config blocks ([#267](https://github.com/mcp-hangar/docs/issues/267)) ([22140fa](https://github.com/mcp-hangar/docs/commit/22140fa74224900303a92e2335b1a8e7544e2b0d))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#261](https://github.com/mcp-hangar/docs/issues/261)) ([22d00ec](https://github.com/mcp-hangar/docs/commit/22d00ecd760846145c43e55eb21bce74ef4ae956))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#270](https://github.com/mcp-hangar/docs/issues/270)) ([90da218](https://github.com/mcp-hangar/docs/commit/90da2180cd3544a1b7b4e478ab53b215870ec3aa))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#274](https://github.com/mcp-hangar/docs/issues/274)) ([34d5485](https://github.com/mcp-hangar/docs/commit/34d5485a4517d1c9f03f167ae35b0daa3bb1f2de))

## [1.1.41](https://github.com/mcp-hangar/docs/compare/v1.1.40...v1.1.41) (2026-08-20)


### Fixed

* **repo:** catch up with the v1alpha2 CRD split, cover 2.13.0, and stop the freshness gate reading its own example ([#260](https://github.com/mcp-hangar/docs/issues/260)) ([911bbba](https://github.com/mcp-hangar/docs/commit/911bbbadb0fab1fbdbb5c475788a5ae8c3dab1a1))


### Changed

* **guides:** mirror the Helm 3/4 support statement into the install docs ([#257](https://github.com/mcp-hangar/docs/issues/257)) ([62ea5d4](https://github.com/mcp-hangar/docs/commit/62ea5d45487eadc5df4e694601b56614bb6c4df9)), closes [#235](https://github.com/mcp-hangar/docs/issues/235)
* **reference:** regenerate the released-artifacts matrix from GHCR ([#259](https://github.com/mcp-hangar/docs/issues/259)) ([fc9e575](https://github.com/mcp-hangar/docs/commit/fc9e5758a0f75ac5b2fba7faf00166ca4e452275))

## [1.1.40](https://github.com/mcp-hangar/docs/compare/v1.1.39...v1.1.40) (2026-08-18)


### Changed

* **guides:** bring over upgrade notes for the latest release ([#253](https://github.com/mcp-hangar/docs/issues/253)) ([2308e09](https://github.com/mcp-hangar/docs/commit/2308e094198c22bd59d4807d2e84ccc1570bb9d3))

## [1.1.39](https://github.com/mcp-hangar/docs/compare/v1.1.38...v1.1.39) (2026-08-18)


### Changed

* **reference:** document truncation/interceptors/hot_loading and correct ADR-020 claims ([#250](https://github.com/mcp-hangar/docs/issues/250)) ([ca986b6](https://github.com/mcp-hangar/docs/commit/ca986b6907304171f8a8fc7979455e0463639f65))

## [1.1.38](https://github.com/mcp-hangar/docs/compare/v1.1.37...v1.1.38) (2026-08-18)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#247](https://github.com/mcp-hangar/docs/issues/247)) ([c6e8301](https://github.com/mcp-hangar/docs/commit/c6e83018395c979eb5a325a3dedb2a9a90196dd1))

## [1.1.37](https://github.com/mcp-hangar/docs/compare/v1.1.36...v1.1.37) (2026-08-18)


### Changed

* **guides:** requireApproval routes to the approval gate since core 2.11.0 ([#243](https://github.com/mcp-hangar/docs/issues/243)) ([b44be02](https://github.com/mcp-hangar/docs/commit/b44be02cf7d24fd297528ad3c4e8694541ab5648))
* **repo:** re-verify DOCS_VALIDATION.md against 2.11.0 and fold in the 2.11.0 upgrade notes ([#245](https://github.com/mcp-hangar/docs/issues/245)) ([1c2ee05](https://github.com/mcp-hangar/docs/commit/1c2ee050f30c66d8eaedbbd0db47147b35f7a72e))

## [1.1.36](https://github.com/mcp-hangar/docs/compare/v1.1.35...v1.1.36) (2026-08-17)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#241](https://github.com/mcp-hangar/docs/issues/241)) ([8001081](https://github.com/mcp-hangar/docs/commit/800108183682012f14feb3ed059bf6fc567eeb79))

## [1.1.35](https://github.com/mcp-hangar/docs/compare/v1.1.34...v1.1.35) (2026-08-17)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#239](https://github.com/mcp-hangar/docs/issues/239)) ([ea703ac](https://github.com/mcp-hangar/docs/commit/ea703acb342bc1b394992027f894a60b7e981f0a))

## [1.1.34](https://github.com/mcp-hangar/docs/compare/v1.1.33...v1.1.34) (2026-08-17)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#236](https://github.com/mcp-hangar/docs/issues/236)) ([7291609](https://github.com/mcp-hangar/docs/commit/7291609b5bcab41d19818bcd6c61b51dc53bf831))

## [1.1.33](https://github.com/mcp-hangar/docs/compare/v1.1.32...v1.1.33) (2026-08-17)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#233](https://github.com/mcp-hangar/docs/issues/233)) ([0df560b](https://github.com/mcp-hangar/docs/commit/0df560b0b37386e07f9239673a4ca96a5978d102))

## [1.1.32](https://github.com/mcp-hangar/docs/compare/v1.1.31...v1.1.32) (2026-08-17)


### Changed

* **architecture:** adr-023 — the MCP Registry entry describes a package, not a service ([#230](https://github.com/mcp-hangar/docs/issues/230)) ([0c92475](https://github.com/mcp-hangar/docs/commit/0c924751ccbf521681a23797b8aca3440b87ad40))
* **guides:** bring over upgrade notes for the latest release ([#231](https://github.com/mcp-hangar/docs/issues/231)) ([417a506](https://github.com/mcp-hangar/docs/commit/417a506cd1ff24247d24573f9d193e12226997fc))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#212](https://github.com/mcp-hangar/docs/issues/212)) ([61759a0](https://github.com/mcp-hangar/docs/commit/61759a0eb8a0162ec8c2efd1217a3756f8563fd5))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#232](https://github.com/mcp-hangar/docs/issues/232)) ([8fefaaa](https://github.com/mcp-hangar/docs/commit/8fefaaaf8ff2a18f38e1ef8350dbaf99c263a78b))

## [1.1.31](https://github.com/mcp-hangar/docs/compare/v1.1.30...v1.1.31) (2026-08-15)


### Changed

* **reference:** stop restating generated versions, and drop the dispatch nobody sends ([#210](https://github.com/mcp-hangar/docs/issues/210)) ([c613b01](https://github.com/mcp-hangar/docs/commit/c613b016e41ad5a16b1bccfe5d680ba05b94a6a0)), closes [#209](https://github.com/mcp-hangar/docs/issues/209)

## [1.1.30](https://github.com/mcp-hangar/docs/compare/v1.1.29...v1.1.30) (2026-08-15)


### Changed

* **reference:** regenerate the released-artifacts matrix from GHCR ([#207](https://github.com/mcp-hangar/docs/issues/207)) ([1d83c17](https://github.com/mcp-hangar/docs/commit/1d83c177e2d179ded85788915cdda0103f157c49))

## [1.1.29](https://github.com/mcp-hangar/docs/compare/v1.1.28...v1.1.29) (2026-08-15)


### Changed

* **guides:** make the testing guide describe the suite that exists ([#205](https://github.com/mcp-hangar/docs/issues/205)) ([7eec727](https://github.com/mcp-hangar/docs/commit/7eec727d51b75c03dae087a42e930896ab5b7105))
* **guides:** point observability at the chart, not core's deleted monitoring/ ([#204](https://github.com/mcp-hangar/docs/issues/204)) ([7c37662](https://github.com/mcp-hangar/docs/commit/7c3766278303a899c96fc473dcd458c401d22411))

## [1.1.28](https://github.com/mcp-hangar/docs/compare/v1.1.27...v1.1.28) (2026-08-14)


### Changed

* **guides:** KUBERNETES.md teaches only fields the operator honours ([#202](https://github.com/mcp-hangar/docs/issues/202)) ([148301a](https://github.com/mcp-hangar/docs/commit/148301aaf5935d78c2cfeaf1ba10b3884998252b))

## [1.1.27](https://github.com/mcp-hangar/docs/compare/v1.1.26...v1.1.27) (2026-08-14)


### Changed

* **cookbook:** sticky routing is a requirement of running replicas ([#195](https://github.com/mcp-hangar/docs/issues/195)) ([7ca06b9](https://github.com/mcp-hangar/docs/commit/7ca06b9e2c3b85f62e99f1e6844d74e29c2ff139))
* **guides:** a replica set no longer requires sticky routing ([#199](https://github.com/mcp-hangar/docs/issues/199)) ([ad46144](https://github.com/mcp-hangar/docs/commit/ad461449e29050f2aae546cf26e351d89fde10ae))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#201](https://github.com/mcp-hangar/docs/issues/201)) ([2cee7d1](https://github.com/mcp-hangar/docs/commit/2cee7d13fac0d2e2faecb094a62196b9470d15e5))
* **reference:** the version surfaces move to 2.7.0 ([#200](https://github.com/mcp-hangar/docs/issues/200)) ([12126fe](https://github.com/mcp-hangar/docs/commit/12126fe23fec87d69638b7c1442fd39bd63ea607))

## [1.1.26](https://github.com/mcp-hangar/docs/compare/v1.1.25...v1.1.26) (2026-08-12)


### Changed

* **guides:** approval delivery routes, is named after its surface, and says when it is silent ([#191](https://github.com/mcp-hangar/docs/issues/191)) ([e22d979](https://github.com/mcp-hangar/docs/commit/e22d9796ffda4b023bb6d97320614a3849a41aa3))

## [1.1.25](https://github.com/mcp-hangar/docs/compare/v1.1.24...v1.1.25) (2026-08-11)


### Changed

* **repo:** draw the diagrams instead of spelling them in ASCII ([#189](https://github.com/mcp-hangar/docs/issues/189)) ([0fbd390](https://github.com/mcp-hangar/docs/commit/0fbd390f196a9e1958c00e5d63fa06ef577bf43e))

## [1.1.24](https://github.com/mcp-hangar/docs/compare/v1.1.23...v1.1.24) (2026-08-11)


### Changed

* **architecture:** record two decisions the code was carrying in comments ([#185](https://github.com/mcp-hangar/docs/issues/185)) ([4983bcf](https://github.com/mcp-hangar/docs/commit/4983bcf7e7498e0fc9f16cc6430887bf31cf0aca))
* **reference:** the upgrade note for 2.6.0 ([#187](https://github.com/mcp-hangar/docs/issues/187)) ([1e1d162](https://github.com/mcp-hangar/docs/commit/1e1d16261a61be272a48141c64895bf85bd80eb0))
* **reference:** the version surfaces move to 2.6.0 ([#188](https://github.com/mcp-hangar/docs/issues/188)) ([58f4bb0](https://github.com/mcp-hangar/docs/commit/58f4bb0f0b6a73832df293f87b574ffb286284d2))

## [1.1.23](https://github.com/mcp-hangar/docs/compare/v1.1.22...v1.1.23) (2026-08-11)


### Changed

* **reference:** the version surfaces move to 2.5.3 ([#183](https://github.com/mcp-hangar/docs/issues/183)) ([1288d52](https://github.com/mcp-hangar/docs/commit/1288d52cf13d5a6ab81802d016c4636048e7ed92))

## [1.1.22](https://github.com/mcp-hangar/docs/compare/v1.1.21...v1.1.22) (2026-08-10)


### Changed

* **release:** the version surfaces move to 2.5.2 ([#181](https://github.com/mcp-hangar/docs/issues/181)) ([aa240b4](https://github.com/mcp-hangar/docs/commit/aa240b4c36a43df068fbdbdfcf03f1fae1c297a3))

## [1.1.21](https://github.com/mcp-hangar/docs/compare/v1.1.20...v1.1.21) (2026-08-10)


### Changed

* **guides:** the connect-time guard survives a restart from 2.5.1 ([#178](https://github.com/mcp-hangar/docs/issues/178)) ([cee253d](https://github.com/mcp-hangar/docs/commit/cee253d81ea3c67dbf1da2ead03b29d95b277c32))
* **release:** the version surfaces and the SSRF caveat move to 2.5.1 ([#177](https://github.com/mcp-hangar/docs/issues/177)) ([1668bc0](https://github.com/mcp-hangar/docs/commit/1668bc0dc33bed85c63d89f3caefaea854d5570b))

## [1.1.20](https://github.com/mcp-hangar/docs/compare/v1.1.19...v1.1.20) (2026-08-10)


### Changed

* **architecture:** record which of ADR-019's limits coordination settled ([#175](https://github.com/mcp-hangar/docs/issues/175)) ([2c86d5f](https://github.com/mcp-hangar/docs/commit/2c86d5fb8df44e8359069270628f42fff12dfd01))
* **guides:** what the SSRF guard covers, and what a replica set needs installed ([#174](https://github.com/mcp-hangar/docs/issues/174)) ([2a5a36d](https://github.com/mcp-hangar/docs/commit/2a5a36d50751cacfae74ed0814f0cb60fb5eb054))
* **reference:** the reference surfaces 2.5.0 changed ([#172](https://github.com/mcp-hangar/docs/issues/172)) ([5e19b40](https://github.com/mcp-hangar/docs/commit/5e19b406ada2731de4b8538be21e3e61ce3a16d9))
* **release:** the pages that name a version name 2.5.0 ([#173](https://github.com/mcp-hangar/docs/issues/173)) ([a1db213](https://github.com/mcp-hangar/docs/commit/a1db2138cbbe964686e5345d6ac8ed509cf0de61))
* **repo:** one changelog file, and release-please writes to it ([#171](https://github.com/mcp-hangar/docs/issues/171)) ([1f41794](https://github.com/mcp-hangar/docs/commit/1f417943b335678ccc2e379dfab8de5d4829711c))

## [1.1.19](https://github.com/mcp-hangar/docs/compare/v1.1.18...v1.1.19) (2026-08-10)


### Changed

* **guides:** point the deepest pages back at the concept behind them ([#168](https://github.com/mcp-hangar/docs/issues/168)) ([1849ef0](https://github.com/mcp-hangar/docs/commit/1849ef088f41493a36c963db2edc979fb9f0d411))
* **operations:** write down the release surfaces so they stop drifting ([#169](https://github.com/mcp-hangar/docs/issues/169)) ([fd0cd9c](https://github.com/mcp-hangar/docs/commit/fd0cd9c85faef0abe99456960a01c54501e4d334))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#165](https://github.com/mcp-hangar/docs/issues/165)) ([352e16f](https://github.com/mcp-hangar/docs/commit/352e16f01006b9f87616ba1f986c586a48aa796e))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#167](https://github.com/mcp-hangar/docs/issues/167)) ([d03c9a4](https://github.com/mcp-hangar/docs/commit/d03c9a4a72876f1ce2b90f1caeb00c08f9000e7b))
* **security:** settle MCP04 and MCP09 against the operator source ([#170](https://github.com/mcp-hangar/docs/issues/170)) ([5b7eee5](https://github.com/mcp-hangar/docs/commit/5b7eee508132ec3ab399176cff11f9929e3fef6b))

## [1.1.18](https://github.com/mcp-hangar/docs/compare/v1.1.17...v1.1.18) (2026-08-09)


### Changed

* discovery source-management Preview + connect-time SSRF + pg pooling ([#162](https://github.com/mcp-hangar/docs/issues/162)) ([55f2448](https://github.com/mcp-hangar/docs/commit/55f24487dab758304fa703ae5c90b2927ba9e1ed))
* **release:** advertise mcp-hangar 2.5.0 ([#164](https://github.com/mcp-hangar/docs/issues/164)) ([2c51c6d](https://github.com/mcp-hangar/docs/commit/2c51c6d6061295ea9f771bf025eeb48a4f7e7a3c))

## [1.1.17](https://github.com/mcp-hangar/docs/compare/v1.1.16...v1.1.17) (2026-08-08)


### Changed

* **reference:** the CLI and the source listing say what they do ([#159](https://github.com/mcp-hangar/docs/issues/159)) ([54a92fb](https://github.com/mcp-hangar/docs/commit/54a92fb1f0943855e0756d6aa76ea75deaf7fe85))
* **release:** the upgrade note for 2.5.0 ([#160](https://github.com/mcp-hangar/docs/issues/160)) ([b5ff3e7](https://github.com/mcp-hangar/docs/commit/b5ff3e7192187c260c9bcdc3255f63820655df53))

## [1.1.16](https://github.com/mcp-hangar/docs/compare/v1.1.15...v1.1.16) (2026-08-08)


### Changed

* **guides:** the recipes can be run again ([#154](https://github.com/mcp-hangar/docs/issues/154)) ([ec5a913](https://github.com/mcp-hangar/docs/commit/ec5a913f216a448f527e479e4a46b0b567aa156a))
* **guides:** three dead ends that are no longer dead ([#158](https://github.com/mcp-hangar/docs/issues/158)) ([2124ff4](https://github.com/mcp-hangar/docs/commit/2124ff44712d8ffa895fc6d0844b276b42e3dc0a))
* **reference:** remove two knobs nothing reads, and correct a third ([#157](https://github.com/mcp-hangar/docs/issues/157)) ([38cc999](https://github.com/mcp-hangar/docs/commit/38cc999bc8072cbef3aaa616b6303698971e5147))
* **reference:** the REST reference matches the API ([#156](https://github.com/mcp-hangar/docs/issues/156)) ([b07e563](https://github.com/mcp-hangar/docs/commit/b07e563319ea7a02b6407162d9da417fe06f135a))

## [1.1.15](https://github.com/mcp-hangar/docs/compare/v1.1.14...v1.1.15) (2026-08-07)


### Changed

* **architecture:** ADR-019, one storage decision and two backends ([#149](https://github.com/mcp-hangar/docs/issues/149)) ([d028c7d](https://github.com/mcp-hangar/docs/commit/d028c7d03574c31491b41f58a3ed437b03793a42))
* **architecture:** the tool catalogue is not a projection, and the tenure is the holder's ([#152](https://github.com/mcp-hangar/docs/issues/152)) ([91e0099](https://github.com/mcp-hangar/docs/commit/91e009907cbacf30e3ce62e10dcd7cba6125c832))
* **architecture:** what it takes to run more than one gateway (ADR-020) ([#150](https://github.com/mcp-hangar/docs/issues/150)) ([f40558a](https://github.com/mcp-hangar/docs/commit/f40558a9ef4176e699f141d9a52fb3e9e15b0cba))
* **guides:** running more than one replica, and the config that decides it ([#151](https://github.com/mcp-hangar/docs/issues/151)) ([ef1bd42](https://github.com/mcp-hangar/docs/commit/ef1bd42a946a747e373529e17d2da0fa84a34dd7))
* **guides:** stop recommending a multi-replica deployment that breaks approvals ([#148](https://github.com/mcp-hangar/docs/issues/148)) ([6f0ba55](https://github.com/mcp-hangar/docs/commit/6f0ba55b690da60f2fec2c73265c9040ea9f2218))
* **guides:** the recipes a second replica changes ([#153](https://github.com/mcp-hangar/docs/issues/153)) ([c0ed65a](https://github.com/mcp-hangar/docs/commit/c0ed65a9b4b4b18a7ea5e26f0b6eba842f55626a))
* **release:** move the version surfaces to 2.4.0, and write the upgrade note ([#146](https://github.com/mcp-hangar/docs/issues/146)) ([d6129f8](https://github.com/mcp-hangar/docs/commit/d6129f80e0befd8e5c6861bc9df5b816b3202ae3))

## [1.1.14](https://github.com/mcp-hangar/docs/compare/v1.1.13...v1.1.14) (2026-08-05)


### Changed

* **architecture:** ADR-018, event sourcing as actually wired ([#144](https://github.com/mcp-hangar/docs/issues/144)) ([21326d9](https://github.com/mcp-hangar/docs/commit/21326d9b4e1320ee5b1c7a5822bab7d04fa08ff7))

## [1.1.13](https://github.com/mcp-hangar/docs/compare/v1.1.12...v1.1.13) (2026-08-05)


### Changed

* **guides:** document extending discovery and the namespace policy move ([#140](https://github.com/mcp-hangar/docs/issues/140)) ([0cd084f](https://github.com/mcp-hangar/docs/commit/0cd084fdbec42d3b4844f836099fe201fac8b1a2))
* **guides:** install instructions that work, and two claims that did not ([#143](https://github.com/mcp-hangar/docs/issues/143)) ([c2822b2](https://github.com/mcp-hangar/docs/commit/c2822b25f0866189f495f11b03d76e1acb3ce428))

## [1.1.12](https://github.com/mcp-hangar/docs/compare/v1.1.11...v1.1.12) (2026-08-05)


### Changed

* **guides:** document the changelog-fragment convention ([#138](https://github.com/mcp-hangar/docs/issues/138)) ([80e8be4](https://github.com/mcp-hangar/docs/commit/80e8be488ceed7008bb4701b892745c4ecd25c64))

## [1.1.11](https://github.com/mcp-hangar/docs/compare/v1.1.10...v1.1.11) (2026-08-04)


### Changed

* **guides:** renumber the upgrade note to 2.3.0 and add the launcher removal ([#136](https://github.com/mcp-hangar/docs/issues/136)) ([922687a](https://github.com/mcp-hangar/docs/commit/922687a90078514453b70753d07cc9a827083586))

## [1.1.10](https://github.com/mcp-hangar/docs/compare/v1.1.9...v1.1.10) (2026-08-04)


### Changed

* **architecture:** lock_hierarchy moved to the shared kernel ([#135](https://github.com/mcp-hangar/docs/issues/135)) ([004a48a](https://github.com/mcp-hangar/docs/commit/004a48a63e0e7e531fb2e61f9f1910edefcfa829))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#130](https://github.com/mcp-hangar/docs/issues/130)) ([63f4b60](https://github.com/mcp-hangar/docs/commit/63f4b60c8af9115514c7de4fce491bb6f064a837))
* **release:** move the version surfaces to core 2.2.1 ([#131](https://github.com/mcp-hangar/docs/issues/131)) ([53fbbaa](https://github.com/mcp-hangar/docs/commit/53fbbaac6dfe5bcffd35f52582250310b5a7ba2c))
* **upgrade:** add the 2.2.2 note for the event-sourcing auth store ([#134](https://github.com/mcp-hangar/docs/issues/134)) ([faeae19](https://github.com/mcp-hangar/docs/commit/faeae19b9838a9ffa4fd5e51bf35407cf7fb7095))

## [1.1.9](https://github.com/mcp-hangar/docs/compare/v1.1.8...v1.1.9) (2026-08-03)


### Changed

* **reference:** document the 2.2.0 upgrade and correct the role table ([#128](https://github.com/mcp-hangar/docs/issues/128)) ([dbe14b6](https://github.com/mcp-hangar/docs/commit/dbe14b6b5200a118edb3baf77dea921508eed579))

## [1.1.8](https://github.com/mcp-hangar/docs/compare/v1.1.7...v1.1.8) (2026-08-01)


### Changed

* **guides:** state what argument secret-pattern scanning does not catch ([#126](https://github.com/mcp-hangar/docs/issues/126)) ([2e7e30e](https://github.com/mcp-hangar/docs/commit/2e7e30e812daeba55d6f5f0f43e7c46b1c648217))

## [1.1.7](https://github.com/mcp-hangar/docs/compare/v1.1.6...v1.1.7) (2026-08-01)


### Changed

* **release:** bump current core to 2.1.1 ([#124](https://github.com/mcp-hangar/docs/issues/124)) ([56d4142](https://github.com/mcp-hangar/docs/commit/56d4142e17411e871fb0ca165a7b1bb398089aef))

## [1.1.6](https://github.com/mcp-hangar/docs/compare/v1.1.5...v1.1.6) (2026-08-01)


### Changed

* **reference:** document the approval gate and move version surfaces to 2.1.0 ([#122](https://github.com/mcp-hangar/docs/issues/122)) ([f94c218](https://github.com/mcp-hangar/docs/commit/f94c218ef0a4582547d0a70d40939a723734ad71))

## [1.1.5](https://github.com/mcp-hangar/docs/compare/v1.1.4...v1.1.5) (2026-07-31)


### Changed

* **release:** move the version surfaces to core 2.0.1 ([#120](https://github.com/mcp-hangar/docs/issues/120)) ([ea185a4](https://github.com/mcp-hangar/docs/commit/ea185a4fd0bee694fe0a84838a05e412c9c32862))

## [1.1.4](https://github.com/mcp-hangar/docs/compare/v1.1.3...v1.1.4) (2026-07-31)


### Changed

* **guides:** correct the RBAC role table against roles.py ([#119](https://github.com/mcp-hangar/docs/issues/119)) ([43809ef](https://github.com/mcp-hangar/docs/commit/43809ef8413d00f91086353fdc9b504094075d07))
* **guides:** fix the API paths and framing that reach AI consumers verbatim ([#118](https://github.com/mcp-hangar/docs/issues/118)) ([dec9824](https://github.com/mcp-hangar/docs/commit/dec982462555a8f870148f22dbc4b494b8bf7c75))
* **reference:** fix what the first 2.0.0 pass missed ([#116](https://github.com/mcp-hangar/docs/issues/116)) ([62b75d9](https://github.com/mcp-hangar/docs/commit/62b75d9a3f1be1f8424ab373fa3d68e74a89c231))
* **reference:** move the compatibility matrix onto the 2.0.0 line ([#115](https://github.com/mcp-hangar/docs/issues/115)) ([7915ceb](https://github.com/mcp-hangar/docs/commit/7915ceb44cd9bd03c3e564cc77051d140fe25c57))
* **reference:** regenerate the released-artifacts matrix from GHCR ([#114](https://github.com/mcp-hangar/docs/issues/114)) ([57f6956](https://github.com/mcp-hangar/docs/commit/57f6956db774f4ea83f2906855093278c7332a17))
* **reference:** the chart that installs 2.0.0 exists now ([#117](https://github.com/mcp-hangar/docs/issues/117)) ([daf8f1c](https://github.com/mcp-hangar/docs/commit/daf8f1c659d617ebe181f7af623143ea4b951a7f))
* **release:** move the documentation to 2.0.0 ([#112](https://github.com/mcp-hangar/docs/issues/112)) ([5de8fea](https://github.com/mcp-hangar/docs/commit/5de8fea95aeb0bd45c7cf6d3b3934c10498e9700))

## [1.1.3](https://github.com/mcp-hangar/docs/compare/v1.1.2...v1.1.3) (2026-07-29)


### Changed

* **architecture:** add ADR-016 and the approval adapter guide ([#109](https://github.com/mcp-hangar/docs/issues/109)) ([c8308f3](https://github.com/mcp-hangar/docs/commit/c8308f30b9d96e9bc2fac830bea30ef116678e0b))
* **architecture:** add ADR-017 on the approval input-request namespace ([#111](https://github.com/mcp-hangar/docs/issues/111)) ([f72dad8](https://github.com/mcp-hangar/docs/commit/f72dad878dca8ffddebc5f79a34f47127824c296))

## [1.1.2](https://github.com/mcp-hangar/docs/compare/v1.1.1...v1.1.2) (2026-07-28)


### Changed

* **architecture:** record that the Tasks wire is vendored, not taken from the SDK ([#99](https://github.com/mcp-hangar/docs/issues/99)) ([80b13bc](https://github.com/mcp-hangar/docs/commit/80b13bcf8d407a185e71cc472cfe926c3cbc6adc))
* **guides:** bring the governed-tasks pages back to what actually ships ([#101](https://github.com/mcp-hangar/docs/issues/101)) ([15121d4](https://github.com/mcp-hangar/docs/commit/15121d4164e25806e9fa19c42eae212cc273ebd1))
* **guides:** move to 2.0.0rc3 and retire the gap warnings ([#104](https://github.com/mcp-hangar/docs/issues/104)) ([3fcceb3](https://github.com/mcp-hangar/docs/commit/3fcceb33fb154c6b120052e36adc99880a023508))
* **guides:** record that the task relay is on by default again ([#102](https://github.com/mcp-hangar/docs/issues/102)) ([50025f0](https://github.com/mcp-hangar/docs/commit/50025f06498e158fd7b281e219ad23560c7d0d5f))
* **guides:** stop the tasks pages contradicting themselves and the artifact ([#103](https://github.com/mcp-hangar/docs/issues/103)) ([bb2b245](https://github.com/mcp-hangar/docs/commit/bb2b24594a9720280b42854547044b58acfc3a1b))
* **reference:** move the version surfaces to 1.6.3 and fix a dead anchor ([#106](https://github.com/mcp-hangar/docs/issues/106)) ([5d3d2a8](https://github.com/mcp-hangar/docs/commit/5d3d2a80ab7998108ad6cd96996efe25e6668bb3))
* **reference:** the compatibility matrix still named the rc.1 candidate ([#105](https://github.com/mcp-hangar/docs/issues/105)) ([781f8d4](https://github.com/mcp-hangar/docs/commit/781f8d475ac3aeba6b5664f0e5a09ca86308b18e))

## [1.1.1](https://github.com/mcp-hangar/docs/compare/v1.1.0...v1.1.1) (2026-07-27)


### Changed

* **reference:** move the version surfaces to core 1.6.2 and the 2.0.0rc1 candidate ([#92](https://github.com/mcp-hangar/docs/issues/92)) ([9e7262f](https://github.com/mcp-hangar/docs/commit/9e7262fbb8b2b11c7438a92bd55e0d940d221471))
* **reference:** resync the artifact matrix after both charts published ([#94](https://github.com/mcp-hangar/docs/issues/94)) ([e36926b](https://github.com/mcp-hangar/docs/commit/e36926b59c54cfb88d9667c77984f12b771dbea1))

## [1.1.0](https://github.com/mcp-hangar/docs/compare/v1.0.4...v1.1.0) (2026-07-26)


### Added

* **guides:** renovation phase 1 — truth-now docs for 1.6.0 ([#87](https://github.com/mcp-hangar/docs/issues/87)) ([2543475](https://github.com/mcp-hangar/docs/commit/25434754adb82b7b382eea0ee0747e0bd86fc1b0))
* **guides:** renovation phase 2 — governed tasks guide + v2 preview notes ([#88](https://github.com/mcp-hangar/docs/issues/88)) ([ef58f40](https://github.com/mcp-hangar/docs/commit/ef58f400ba6dfca11bda494023aab3333338e595))


### Fixed

* **release:** drop stale pre-v0.14.0 release caveats ([#89](https://github.com/mcp-hangar/docs/issues/89)) ([d0adc57](https://github.com/mcp-hangar/docs/commit/d0adc57fe59fb7d493c443e4badd848bf00fb1ac))


### Changed

* accuracy/currency review — align content to the current project state ([cb72bd6](https://github.com/mcp-hangar/docs/commit/cb72bd6b39a15689daf9ad6974a4e121b917884a))
* **adr-014:** record task-relay activation (2026-07-22) ([#86](https://github.com/mcp-hangar/docs/issues/86)) ([743a820](https://github.com/mcp-hangar/docs/commit/743a8203f6a406b21103f641c311652238fe20ee))
* **adr:** ADR-013 egress policy enforcement model (MCPEgressPolicy) ([#72](https://github.com/mcp-hangar/docs/issues/72)) ([8e2480d](https://github.com/mcp-hangar/docs/commit/8e2480d60ad9b7b1a279e01cb24cac13a59e9b7a))
* **adr:** amend ADR-009 with the prerelease / pre-GA branch lane ([#77](https://github.com/mcp-hangar/docs/issues/77)) ([ba4749e](https://github.com/mcp-hangar/docs/commit/ba4749e664d747cf106550ff1cc615ee258e91d4))
* **architecture:** add ADR-012 (interceptor SEP-pin tracking policy) ([#70](https://github.com/mcp-hangar/docs/issues/70)) ([6ac3f1d](https://github.com/mcp-hangar/docs/commit/6ac3f1d438f30b391d559f5ce2ca00cdcafd2094))
* **architecture:** add ADR-014 (tasks relayed with governance, partially supersedes ADR-008) ([#78](https://github.com/mcp-hangar/docs/issues/78)) ([1aaa1a6](https://github.com/mcp-hangar/docs/commit/1aaa1a6353f1d6a58c0a17bbea19db84fe3924a8))
* **architecture:** correct ADR-009 amendment — prereleases publish to prod PyPI ([#85](https://github.com/mcp-hangar/docs/issues/85)) ([37f4288](https://github.com/mcp-hangar/docs/commit/37f428839611dadb44dcb0b55c4a39479b4d72c9))
* **architecture:** ratify ADR-014 (Proposed -&gt; Accepted) ([#79](https://github.com/mcp-hangar/docs/issues/79)) ([469e5ac](https://github.com/mcp-hangar/docs/commit/469e5ac72b94cd5a4a432c13fcbb6d24d2b7e460))
* bump version surfaces to core 1.6.1 + v2 preview 2.0.0a2 ([#90](https://github.com/mcp-hangar/docs/issues/90)) ([347a21c](https://github.com/mcp-hangar/docs/commit/347a21cb96be44956fa200daa46fc3500e641c8e))
* currency pass — v0.14.0 L7 delivery, release matrix, rebuilt architecture overview ([8ca8381](https://github.com/mcp-hangar/docs/commit/8ca838159acee61030b4524c316d685789a141c2))
* **guides:** add the MCPEgressPolicy egress policy guide ([#73](https://github.com/mcp-hangar/docs/issues/73)) ([fda8656](https://github.com/mcp-hangar/docs/commit/fda86566d082206806bbea3a7667420e1dd368d5))
* **guides:** reflect the 1.6.0 observability/semconv changes ([#76](https://github.com/mcp-hangar/docs/issues/76)) ([5dfd3fb](https://github.com/mcp-hangar/docs/commit/5dfd3fb41adda4db13c613cbe7185eba0ec7a628))
* **guides:** refresh MCPEgressPolicy guide for the completed feature ([#74](https://github.com/mcp-hangar/docs/issues/74)) ([2df3798](https://github.com/mcp-hangar/docs/commit/2df37988310c09db04ca43d8344c66a5574e9421))
* **reference:** add operational runbooks for the shipped alerts ([#75](https://github.com/mcp-hangar/docs/issues/75)) ([a06dd93](https://github.com/mcp-hangar/docs/commit/a06dd9300a764385ade91768ab1bb93d51259d28))
* strip 'enterprise' tier/marketing framing (no paid tier) ([e046c8c](https://github.com/mcp-hangar/docs/commit/e046c8c131729de53c92087c162ee5afad07535b))

## [1.0.4](https://github.com/mcp-hangar/docs/compare/v1.0.3...v1.0.4) (2026-07-18)


### Changed

* **architecture:** add ADR-011 (single source of truth for cross-repo facts) ([#68](https://github.com/mcp-hangar/docs/issues/68)) ([ae530b5](https://github.com/mcp-hangar/docs/commit/ae530b5dfa36ccbb882afe43e9ea7362b9dadba4))
* **guides:** fix stale github.io helm-repo refs to OCI + add domain-lint (ADR-011) ([#69](https://github.com/mcp-hangar/docs/issues/69)) ([cd9360e](https://github.com/mcp-hangar/docs/commit/cd9360eb2dc91a1e54560c61e885f0b9afb33001))
* **reference:** add OWASP MCP Top 10 coverage page ([#66](https://github.com/mcp-hangar/docs/issues/66)) ([a01ce74](https://github.com/mcp-hangar/docs/commit/a01ce7440be9163d99e2ecb8fa8a20f100f5a982))

## [1.0.3](https://github.com/mcp-hangar/docs/compare/v1.0.2...v1.0.3) (2026-07-18)


### Changed

* **architecture:** add ADR-010 retiring the agent + Hangar Cloud tier ([#52](https://github.com/mcp-hangar/docs/issues/52)) ([858c173](https://github.com/mcp-hangar/docs/commit/858c173a94b22c2090cae286133eaed5284cf7a1))
* **reference:** add EU AI Act / SOC 2 compliance posture doc ([#55](https://github.com/mcp-hangar/docs/issues/55)) ([b5fd9d9](https://github.com/mcp-hangar/docs/commit/b5fd9d97292c47bfb92f863dfae1d398a9b6b7ff))
* **reference:** generate the released-artifacts matrix + immutable-tags status (Track 2) ([#56](https://github.com/mcp-hangar/docs/issues/56)) ([c52fd54](https://github.com/mcp-hangar/docs/commit/c52fd54755f11d626b73c741b7f55c8f105a4ffb))
* **reference:** update compatibility matrix to core 1.5.1 ([#53](https://github.com/mcp-hangar/docs/issues/53)) ([fb1cace](https://github.com/mcp-hangar/docs/commit/fb1cace69190714111ad701acc0e81ae8da6f3c2))
* **release:** correct the chart install status and record mutable chart tags ([#46](https://github.com/mcp-hangar/docs/issues/46)) ([2bd19ff](https://github.com/mcp-hangar/docs/commit/2bd19ff0febb119340ce97ab4e0e588a35183ac8))
* **repo:** retire hangar-agent / Hangar Cloud references ([#51](https://github.com/mcp-hangar/docs/issues/51)) ([91561fd](https://github.com/mcp-hangar/docs/commit/91561fd65297afc4f6d0ffa5ef6f059caaccaac5))

## [1.0.2](https://github.com/mcp-hangar/docs/compare/v1.0.1...v1.0.2) (2026-07-16)


### Changed

* **guides:** correct contributing and git-flow for the multi-repo topology ([#44](https://github.com/mcp-hangar/docs/issues/44)) ([ed5a858](https://github.com/mcp-hangar/docs/commit/ed5a8580adcde05a7e6f21a10ea23b753777da4b))
* **reference:** document event_store fail-fast and non-loopback auth requirement ([#42](https://github.com/mcp-hangar/docs/issues/42)) ([1fe2671](https://github.com/mcp-hangar/docs/commit/1fe267131ebcabdce5de18ba00877d448cf36be9))
* **release:** record the validated kubernetes range and the chart install status ([#45](https://github.com/mcp-hangar/docs/issues/45)) ([6bfb7aa](https://github.com/mcp-hangar/docs/commit/6bfb7aafbb5cdd0a77ec4ba83801a46652d6c18c))

## [1.0.1](https://github.com/mcp-hangar/docs/compare/v1.0.0...v1.0.1) (2026-07-15)


### Changed

* **reference:** document the config.yaml command-bus rate_limit block (1.5.0) ([#40](https://github.com/mcp-hangar/docs/issues/40)) ([49768f3](https://github.com/mcp-hangar/docs/commit/49768f3a505370678d927cb11bb1f4042abb31e9))

## 1.0.0 (2026-07-15)


### Added

* **content:** migrate public docs from mcp-hangar/docs/ ([0e4232f](https://github.com/mcp-hangar/docs/commit/0e4232f3906ba780baf4edb520b4e0459744529a)), closes [#2](https://github.com/mcp-hangar/docs/issues/2)


### Changed

* **architecture:** add ADR-008 -- task governance is relay-only ([#12](https://github.com/mcp-hangar/docs/issues/12)) ([9321f43](https://github.com/mcp-hangar/docs/commit/9321f439847b14a8eb52bb23f8a4e04768c85a6c))
* **architecture:** draft ADR-009 independent release topology ([#32](https://github.com/mcp-hangar/docs/issues/32)) ([cf5c4de](https://github.com/mcp-hangar/docs/commit/cf5c4ded9e0e9af430d904445f48872258b501a8))
* **content:** document mcp-hangar 1.3.0 ([710b29a](https://github.com/mcp-hangar/docs/commit/710b29a89672a8d9fd302afab70ffa3a9f594c44))
* **cookbook:** add 1.3 digest pinning upgrade recipe ([a3832ce](https://github.com/mcp-hangar/docs/commit/a3832cee41f6f8c2b54275bf2d0fc86dfdc42acf))
* **cookbook:** add interceptor discovery recipe ([73e8d08](https://github.com/mcp-hangar/docs/commit/73e8d086d07a0663ac4b80a19c5b16927b02af68))
* **guides:** add a progressive deployment playbook ([#23](https://github.com/mcp-hangar/docs/issues/23)) ([9f21a91](https://github.com/mcp-hangar/docs/commit/9f21a91d90cb4f1314a13e93d08a4b30193e3de5))
* **guides:** add external multi-tenant OIDC front door cookbook ([#26](https://github.com/mcp-hangar/docs/issues/26)) ([982bbe2](https://github.com/mcp-hangar/docs/commit/982bbe23a445e567a458c53c55eeccb9defeafa6))
* **guides:** add local dev and staging deployment profiles cookbook ([#25](https://github.com/mcp-hangar/docs/issues/25)) ([20f3cb0](https://github.com/mcp-hangar/docs/commit/20f3cb00de9650e38c90e2abaa33f7c640191a15))
* **guides:** add production read-only and controlled-write boundaries cookbook ([#24](https://github.com/mcp-hangar/docs/issues/24)) ([71c5248](https://github.com/mcp-hangar/docs/commit/71c5248d8743f44ed03bff31d77332469ee0b93a))
* **guides:** cookbook harden a public authenticated MCP gateway ([#29](https://github.com/mcp-hangar/docs/issues/29)) ([37b7172](https://github.com/mcp-hangar/docs/commit/37b7172ca523d3508d8560a2e11c0f99d6cc54a9)), closes [#21](https://github.com/mcp-hangar/docs/issues/21)
* **guides:** correct rate-limit scope in cookbook 06 ([#15](https://github.com/mcp-hangar/docs/issues/15)) ([c20f65a](https://github.com/mcp-hangar/docs/commit/c20f65ac2dbf6eebd9bea2cc0f90ee12675e6d4d))
* **guides:** document mcp-hangar 1.4.0 and add 1.4 cookbooks ([#8](https://github.com/mcp-hangar/docs/issues/8)) ([9cda48c](https://github.com/mcp-hangar/docs/commit/9cda48c1e9b4dfb96397f0e00518b54be0533513))
* **guides:** fix drifted cookbook recipes against 1.4.0 source ([#9](https://github.com/mcp-hangar/docs/issues/9)) ([9591ffc](https://github.com/mcp-hangar/docs/commit/9591ffce2b4acf464c562693b2bd6073e3b2b011))
* **guides:** fix duplicated recipe numbers in cookbook 21 and 22 ([#31](https://github.com/mcp-hangar/docs/issues/31)) ([a52521f](https://github.com/mcp-hangar/docs/commit/a52521f245e23be164ddce86972303bdb24df0d1)), closes [#30](https://github.com/mcp-hangar/docs/issues/30)
* **guides:** use mcp-hangar as the Kubernetes namespace in examples ([#36](https://github.com/mcp-hangar/docs/issues/36)) ([62d9806](https://github.com/mcp-hangar/docs/commit/62d9806efe7f82e22b1d81b01736cbf9a4155686))
* **release:** add 1.5.0 upgrade notes, CLI auth command, and compatibility matrix ([#39](https://github.com/mcp-hangar/docs/issues/39)) ([57bbe9b](https://github.com/mcp-hangar/docs/commit/57bbe9bbf6108249506ae1538639d7804bd0ff4e))
* **release:** add release compatibility and GHCR security policy ([#33](https://github.com/mcp-hangar/docs/issues/33)) ([08a41c9](https://github.com/mcp-hangar/docs/commit/08a41c993d2285cf5c61f445e1e91a65cd8d4fb1))
* **release:** add Releases & Artifacts install index ([#11](https://github.com/mcp-hangar/docs/issues/11)) ([6808a91](https://github.com/mcp-hangar/docs/commit/6808a91a25137f7d7a3ac11f51c50ff48ce58b2d))
* **release:** correct the core image as signed (it already is) ([#38](https://github.com/mcp-hangar/docs/issues/38)) ([3483627](https://github.com/mcp-hangar/docs/commit/34836277ef239e34c47bf5cef196e521938aa4bb))
* **release:** record cosign signing done; all artifacts signed ([#37](https://github.com/mcp-hangar/docs/issues/37)) ([27b75b7](https://github.com/mcp-hangar/docs/commit/27b75b7dceaa760cd774a6f58bc55b0cb67b143d))
* **release:** record verified Helm chart releases; all lanes published ([#35](https://github.com/mcp-hangar/docs/issues/35)) ([ef65e84](https://github.com/mcp-hangar/docs/commit/ef65e84ac16e80c2df7bf060e184cdfbe83cedf6))
* **release:** record verified operator and agent image releases ([#34](https://github.com/mcp-hangar/docs/issues/34)) ([18aba8c](https://github.com/mcp-hangar/docs/commit/18aba8c3108bdfacc662ea5681e69523b2e15c26))
* sync with mcp-hangar source, document 1.3.0, add drift validation ([#7](https://github.com/mcp-hangar/docs/issues/7)) ([45bef08](https://github.com/mcp-hangar/docs/commit/45bef08e07222c2b9062a3ee93810a9ea655772d))
