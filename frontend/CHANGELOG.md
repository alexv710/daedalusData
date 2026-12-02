## [2.1.1](https://github.com/alexv710/daedalusData/compare/v2.1.0...v2.1.1) (2026-12-02)

## [2.1.0](https://github.com/alexv710/daedalusData/compare/v2.0.0...v2.1.0) (2026-11-11)

### Features

* **frontend:** explain the controls and the label assignment in the app ([9e79730](https://github.com/alexv710/daedalusData/commit/9e797307b17c96d494db25dba90660fa8f3779ba)), closes [#300](https://github.com/alexv710/daedalusData/issues/300)

### Bug Fixes

* **frontend:** keep the detail window on a real image and load broken manifests ([4d9f8b5](https://github.com/alexv710/daedalusData/commit/4d9f8b5c568f4225d2f38c359b19db8923797dc9)), closes [#300](https://github.com/alexv710/daedalusData/issues/300)

## [2.0.0](https://github.com/alexv710/daedalusData/compare/v1.2.0...v2.0.0) (2026-09-28)

### ⚠ BREAKING CHANGES

* **deps:** The Docker image moved from `node:24-slim` (Debian bookworm, Python 3.11) to `node:24-trixie-slim` (Debian 13, Python 3.13), which numpy 2.5 requires. Rebuild the image with `docker compose up --build`. Custom notebook code and any extra Python packages need to support Python 3.13.
* **deps:** The frontend moved from Nuxt 3.15 to Nuxt 4.5, with Vite 8 and pinia 3. On an existing install, remove the compose project's `node_modules` volume once before starting, because pnpm cannot upgrade the old install in place.

### Build System

* **deps:** bump GitHub Actions to their current majors ([a0bbd55](https://github.com/alexv710/daedalusData/commit/a0bbd559cc27684f08da9f3cb74ee4bb8b0e6610)), closes [#275](https://github.com/alexv710/daedalusData/issues/275) [#276](https://github.com/alexv710/daedalusData/issues/276) [#277](https://github.com/alexv710/daedalusData/issues/277) [#279](https://github.com/alexv710/daedalusData/issues/279) [#280](https://github.com/alexv710/daedalusData/issues/280)
* **deps:** move the image to Python 3.13 and update the Python stack ([0e9b944](https://github.com/alexv710/daedalusData/commit/0e9b944895913ea1c2d0ac000936371b6b7cf5fa)), closes [#271](https://github.com/alexv710/daedalusData/issues/271) [#273](https://github.com/alexv710/daedalusData/issues/273) [#274](https://github.com/alexv710/daedalusData/issues/274)
* **deps:** upgrade to Nuxt 4.5 and update the frontend dependencies ([763cb92](https://github.com/alexv710/daedalusData/commit/763cb92b92437604514096874392230c9d4c1160)), closes [#261](https://github.com/alexv710/daedalusData/issues/261) [#262](https://github.com/alexv710/daedalusData/issues/262) [#263](https://github.com/alexv710/daedalusData/issues/263) [#266](https://github.com/alexv710/daedalusData/issues/266) [#267](https://github.com/alexv710/daedalusData/issues/267) [#270](https://github.com/alexv710/daedalusData/issues/270) [#278](https://github.com/alexv710/daedalusData/issues/278) [#281](https://github.com/alexv710/daedalusData/issues/281) [#282](https://github.com/alexv710/daedalusData/issues/282) [#283](https://github.com/alexv710/daedalusData/issues/283)

### Miscellaneous Chores

* **notebooks:** re-run the notebooks on Python 3.13 ([989e6fe](https://github.com/alexv710/daedalusData/commit/989e6fe82b9cc1cbc87da9f00db73b255dd5e398))

## [1.2.0](https://github.com/alexv710/daedalusData/compare/v1.1.0...v1.2.0) (2026-09-28)

### Features

* **notebooks:** add label-informed projections ([5331e22](https://github.com/alexv710/daedalusData/commit/5331e2293109f762e0c98c8dfae780866fd23abb)), closes [#143](https://github.com/alexv710/daedalusData/issues/143)

### Bug Fixes

* **notebooks:** encode metadata features with one column per attribute ([9b9e4cd](https://github.com/alexv710/daedalusData/commit/9b9e4cd79af93ca0a7fe2cb77c915b4e88fa8c06)), closes [#143](https://github.com/alexv710/daedalusData/issues/143)

## [1.1.0](https://github.com/alexv710/daedalusData/compare/v1.0.2...v1.1.0) (2026-09-05)

### Features

* make host ports configurable via env ([e0ed2ad](https://github.com/alexv710/daedalusData/commit/e0ed2add8070520133606b9a7055c1925b0b4ebb))

## [1.1.0-dev.2](https://github.com/alexv710/daedalusData/compare/v1.1.0-dev.1...v1.1.0-dev.2) (2026-09-05)

## [1.0.2](https://github.com/alexv710/daedalusData/compare/v1.0.1...v1.0.2) (2026-08-30)

### Bug Fixes

* **deps:** update sharp and uuid to patched versions ([ca746fb](https://github.com/alexv710/daedalusData/commit/ca746fbc4b74a69b44ccc63c7cd20a6c8b852311))

## [1.0.1](https://github.com/alexv710/daedalusData/compare/v1.0.0...v1.0.1) (2026-08-30)

### Bug Fixes

* create data directories on clone and drop stale backend mount ([e47010d](https://github.com/alexv710/daedalusData/commit/e47010d36634640aeef64982693a206b162e8018))
* pin pnpm to the version declared in package.json ([3a99bc3](https://github.com/alexv710/daedalusData/commit/3a99bc30c5176de72fbf4d652db6d98963b90b64))

## 1.0.0 (2025-12-26)

### Features

* :sparkles: Add a Boxplot chart for displaying the metadata ([bab0041](https://github.com/alexv710/daedalusData/commit/bab0041597cbb8256d7f16ac45d48736c160e52b))
* :sparkles: Add a label alphabet manager ([8d33fb4](https://github.com/alexv710/daedalusData/commit/8d33fb4d4ddddaddc6fe43053d58e3bda2e7244b))
* :sparkles: Add a new pinia store for thelabels and the required routes to manage the labels in json files in the mounted dir ([d034b29](https://github.com/alexv710/daedalusData/commit/d034b29d7e815eee1314d86a803609fb76c37085))
* :sparkles: Add a new stepper logic that allows to select successful steps and preview the data there on the index page] ([4f61d17](https://github.com/alexv710/daedalusData/commit/4f61d1753c9cf97500f09bf212df370d0a0ced23))
* :sparkles: Add a projection manifest in the notebook and add loading the projections form the currently selected projection in the frontend ([ed38fc8](https://github.com/alexv710/daedalusData/commit/ed38fc88132bf1082646e3c1943ea1e2233d3b1a))
* :sparkles: Add a very simplistic feature extraction for image and metadata to the notebook, this should be a template for any custom feature extraction ([36e9957](https://github.com/alexv710/daedalusData/commit/36e995763113b2a1a130302e28a9cc30086c6daa))
* :sparkles: Add a violin plot ([5b6c20a](https://github.com/alexv710/daedalusData/commit/5b6c20a08692135d2e9e95d2520f493772fafc97))
* :sparkles: Add an empty page for the Image component with an empty layout ([a3dc019](https://github.com/alexv710/daedalusData/commit/a3dc01977c0e414af3292c9a2e5da23b89594f07))
* :sparkles: Add an ugly projection selector and add it to the analysis page, still very ugly but Ill do styling and the whole overlay later ([9bfc3d6](https://github.com/alexv710/daedalusData/commit/9bfc3d6de312ed637ecc717d8542e3e7118ca829))
* :sparkles: Add delete label functionality ([050956f](https://github.com/alexv710/daedalusData/commit/050956f900480ca3d203a4ca899086d9d7c921ab))
* :sparkles: Add repulsion force, still - still a bit buggy ([6ea7b12](https://github.com/alexv710/daedalusData/commit/6ea7b12aa824b71ce6fda5afad884a848cf25299))
* :sparkles: Add Routes to fetch images and metadata ([78ca6ae](https://github.com/alexv710/daedalusData/commit/78ca6aecd2829b2fef3ba7c188dfb8a8f529f0fb))
* :sparkles: Add sample notebook calculating coordinates for the projection and provide them in individual json files for the frontend to mound and display ([68f10f6](https://github.com/alexv710/daedalusData/commit/68f10f6ed1aabb94cbd1495eac021bcc058599cb))
* :sparkles: Add size scaling of instances and update the three camera and max values for the spread sliders ([184a587](https://github.com/alexv710/daedalusData/commit/184a587228ad9b77daa72a192309c385c48811fe))
* :sparkles: Add the filtering functionality to the application, graying out unselected images, no effect yet on selection ([1d17a0b](https://github.com/alexv710/daedalusData/commit/1d17a0be793bd33eb63c797824e3997e92624cc6))
* :sparkles: Add the highlighting functionality by right clicking the labels and toggling them on and off, also listen to color change and labeled images ([72877cd](https://github.com/alexv710/daedalusData/commit/72877cd8fb385bb77de7affd7bedc115dd6809ae))
* :sparkles: Add the new layout with sidebars to the analysis page ([cc25711](https://github.com/alexv710/daedalusData/commit/cc25711927f7985c8fa46466cd3ea09158f22da2))
* :sparkles: Allow to add images to the selection ([4f3b412](https://github.com/alexv710/daedalusData/commit/4f3b4123e902ffbd2a2c16bede1c6d67d4c5d554))
* :sparkles: Beautify the barchart component ([7361978](https://github.com/alexv710/daedalusData/commit/7361978d1bf774e1cbc3523e3a66a0cfa39ec8df))
* :sparkles: Extend the functionality in the labelStore to add images to labels and reuse as much as possible from the existing routes ([468d34d](https://github.com/alexv710/daedalusData/commit/468d34daac338d7825879e499146471084d6b5a8))
* :sparkles: Extend the label store for adding images to labels ([aaa628e](https://github.com/alexv710/daedalusData/commit/aaa628e92e3291c013a4ce1a3ffc498091fd642c))
* :sparkles: extend the type route to work for all directories, as needed on the index page to show if the right data is present ([9d917bc](https://github.com/alexv710/daedalusData/commit/9d917bcee543ca5d1857c0867240e39db4095a60))
* :sparkles: Finish initial version of the detail image viewer, still rought, especially when to display the new window and when not needs to be improved ([d760c33](https://github.com/alexv710/daedalusData/commit/d760c331badd0d5d82e5cc2ba5eaf4fa7a040aad))
* :sparkles: Keep track of the selected projection also in the pinia store ([f6fb650](https://github.com/alexv710/daedalusData/commit/f6fb65058a2b62920c15b14cf83f8486fc17af3f))
* :sparkles: scale images in the atlas generation based on size ([9519bef](https://github.com/alexv710/daedalusData/commit/9519bef19cb2896f9bc4d6c385c2992ec7644194))
* :sparkles: support different aspect ratios and improve performance in finding hovered meshes ([631573f](https://github.com/alexv710/daedalusData/commit/631573fa4a8b8b1ef4c44dd551335e646b7b307e))
* :sparkles: Update the image highlight for all the selected images ([1ea8cf2](https://github.com/alexv710/daedalusData/commit/1ea8cf29eab418eafcb233d4540e1917e5673b9f))
* :sparkles: Very simplistic component showing the full image for a separate window ([f77049d](https://github.com/alexv710/daedalusData/commit/f77049d2d5aab69f7f87c7c48f7b1d7fe550041a))
* :sparkles: Wrapper, dialog window and changed layout for improved manu handling to add and remove charts on demand ([9019541](https://github.com/alexv710/daedalusData/commit/9019541c45a92cd6f913e4c15ab63f8edbea8619))
* Add a proper loading page that shows what is already done and gives intruction on what is missing ([3dd43bc](https://github.com/alexv710/daedalusData/commit/3dd43bce895e946cf754378e9638aaac24bd8892))
* add a very simplistic atlas generation as an api in nuxt ([bb8c0b4](https://github.com/alexv710/daedalusData/commit/bb8c0b4d55aee0d7e4e2b2621837e1acaa7e5727))
* Add button to link to the scene page ([447e23e](https://github.com/alexv710/daedalusData/commit/447e23e748c4e76659e80f9b6f9060c1bb0dbe2e))
* Add data dir ([cdb1344](https://github.com/alexv710/daedalusData/commit/cdb134457339203856a6f26f5c0116279592c969))
* Add docker build and ignore files ([5b6e4da](https://github.com/alexv710/daedalusData/commit/5b6e4da5c715f2c1ea13a74717edb8e5711e2e65))
* add image store that keeps track of the metadata and the images ([623230a](https://github.com/alexv710/daedalusData/commit/623230a35e7a27a4ec6fc0f661a383952368c4b4))
* Add init db script ([896fdc7](https://github.com/alexv710/daedalusData/commit/896fdc7bc840dbd2e7321d9ba6ef65fc4c42a06c))
* add initial version of the lasso tool and being able to fetch the metadata when clicking/selecting images ([ef11c95](https://github.com/alexv710/daedalusData/commit/ef11c958623f5f0a2b22248cead020c7cf61bdd1))
* Add logic to draw multiple lassos with holding control and make the selection highlight overrule the hover highlight ([102d8e7](https://github.com/alexv710/daedalusData/commit/102d8e79b9e8c01b65ea63079dec2c6cfaa1d6e9))
* Add notebook placeholder ([4cfb951](https://github.com/alexv710/daedalusData/commit/4cfb951619105c32fbe543f129743494d91ac7d0))
* Add simple three dummy scene with controls and resizing ([dee747e](https://github.com/alexv710/daedalusData/commit/dee747e9adc818fe4ea5a8e32c980d7372f1798e))
* add size constraint to atlas generation and improve compatibility ([dabb4a1](https://github.com/alexv710/daedalusData/commit/dabb4a157108510f459aac8c7ed5b31cfd1b8305))
* Add sqllite schema ([a1b9b7c](https://github.com/alexv710/daedalusData/commit/a1b9b7c3d87f5af5fdfadbf09a327d7d44dd4a77))
* Add test dataset from kaggel as showcase and testing, with image and metadata ([d777892](https://github.com/alexv710/daedalusData/commit/d777892042405966f5a57ab28676e16cfc76c433))
* Add the atlas creation button and a preview on the index page ([37b551f](https://github.com/alexv710/daedalusData/commit/37b551fb3988eb3dda18b7ff4c57542b51e1980d))
* Add vitesse template for nuxt ([5738a05](https://github.com/alexv710/daedalusData/commit/5738a059c4c9fd8984a6d75af2cc33177cef3b6a))
* also update the vuetify theme ([94e8c37](https://github.com/alexv710/daedalusData/commit/94e8c3776aa2e5ef41d146af28c7aabe708e30c5))
* Basic starter page, that gives a preview of the available image data ([f9af841](https://github.com/alexv710/daedalusData/commit/f9af841aba11024b5d43657fca4a1e5de25a6aad))
* bump version ([f9d1e89](https://github.com/alexv710/daedalusData/commit/f9d1e894dd157c96f67c82db5c453ad00beb6a3e))
* decouple atlas generation from metadata existance ([15f68ff](https://github.com/alexv710/daedalusData/commit/15f68ff5e94e1534eb514c989fb70a57e449ac6f))
* extend image store to keep track of selected and highlighted images ([23d1787](https://github.com/alexv710/daedalusData/commit/23d1787d03e45d5d9ef0b3fd7ef67ccae1bd4cea))
* fetch all files via a server route ([e1b74a5](https://github.com/alexv710/daedalusData/commit/e1b74a52129abc1ce66feb8d687986b2e08115d6))
* implement file handling API with content type support ([e80816e](https://github.com/alexv710/daedalusData/commit/e80816e79aa54c289df7546b8e90c759d48b8583))
* initial setup for showing the images and adding controls ([95d4c9f](https://github.com/alexv710/daedalusData/commit/95d4c9faeca64439dfea09c2a1a85197b6c63c75))

### Bug Fixes

* :ambulance: fix nuxt version, as newer versions cause the vuetify theme to behave strangely ([6b51506](https://github.com/alexv710/daedalusData/commit/6b51506b74e46ee1ea1952030dd3ecada81fa0ab))
* :bug: Correct highlighting behaviour when left clicking images to lock in the detail window (was not resetting correctly) ([971af76](https://github.com/alexv710/daedalusData/commit/971af76e8e939deff8459a6fe517895354699671))
* :bug: Correct issue that on first render instance backgrounds were not transparent, by adding a slightly higher alpha test and explicit initRendering ([9d2c31a](https://github.com/alexv710/daedalusData/commit/9d2c31a6d0668119c871e38f318e5cb4c835bedd))
* :bug: Mainly ensuring that the instanceToKeyMap is loaded before the scene is initialized, as well as other smaller fixes ([cf1daa8](https://github.com/alexv710/daedalusData/commit/cf1daa8265487035a7dabf117b188d708a81fa49))
* :bug: unselecting categorical values leaves the null values unaffected, previously it would also filter the null values ([5bdcbcf](https://github.com/alexv710/daedalusData/commit/5bdcbcf18d08b4fcb2d8e787476e2876a77c197f))
* :pencil2: Reference the sceneRef correctly, before I reference the const scene in some cases ([68320bc](https://github.com/alexv710/daedalusData/commit/68320bcc7d53a560593cc580097ee3741d80d68a))
* add the png file ending in the image detail window ([0bfecd2](https://github.com/alexv710/daedalusData/commit/0bfecd2fe62887d3daf1533df2fffe6b1cf62eb5))
* bind stepper item values to ensure proper functionality ([a33a106](https://github.com/alexv710/daedalusData/commit/a33a10606879ceed57e813810e5e2a8f66ca066c))
* Clear the chart if no images are selected ([bcf183d](https://github.com/alexv710/daedalusData/commit/bcf183db2e3dea7158afb4bd08a1dd80c3e89a67))
* Confused light and dark mode for the scene background color ([7cc0111](https://github.com/alexv710/daedalusData/commit/7cc0111644b5a48db5fcc03ce6a24051e0f8be8d))
* Debug lasso as boolean and not string ([885e1f7](https://github.com/alexv710/daedalusData/commit/885e1f7e3f1a05ca99c8a29bce76d86a251c7e68))
* df converstion was missing ([ef3ffc2](https://github.com/alexv710/daedalusData/commit/ef3ffc2f38c91bef86148d6af2372436627ce919))
* enable removing a specific violin chart ([d02fc9e](https://github.com/alexv710/daedalusData/commit/d02fc9e92bbf346a100136adee07ebb940e042e5))
* fetch actual image dimensions for the atlas generation ([496aadd](https://github.com/alexv710/daedalusData/commit/496aaddb214b82d85a1d079b3e302828f0cf7434))
* Had issues with docker nitro sock being occupied, rm the process at the start of the compose command to fix this ([d2acfa7](https://github.com/alexv710/daedalusData/commit/d2acfa77b27de8fe675365745838cb2893c39992))
* have all store states with imageids without the file ending ([2706ac1](https://github.com/alexv710/daedalusData/commit/2706ac12e91ff3c93df3af1b86b967db01144d94))
* ignore the semantic versioning commits in the commitlint and lint js ([6d07687](https://github.com/alexv710/daedalusData/commit/6d07687633c2e0bef5ce0db852afffc8cf9aaeb2))
* remove the file ending from the keys, otherwise the map was undefined ([787992e](https://github.com/alexv710/daedalusData/commit/787992e3452a76d301728d55c70ec3883f353d85))
* remove the unocss font, as fetching it always failed ([db4d013](https://github.com/alexv710/daedalusData/commit/db4d0139e185bb3d1e71a114944cbfc571c56ae1))
* reorder attributes in button element for consistency ([cf5ca08](https://github.com/alexv710/daedalusData/commit/cf5ca08ac5895792a7fa9701645e9169f3a68235))
* set alpha to 0 for atlas background ([cd37956](https://github.com/alexv710/daedalusData/commit/cd3795601c663ad8a4f63406fe323e5424740e91))
* update CodeQL action to version 4 for improved analysis ([9effcb3](https://github.com/alexv710/daedalusData/commit/9effcb3682f1df129e3a34bfe78f5b98a92acc19))
* update docker-compose configuration and improve pnpm handling ([1e703b1](https://github.com/alexv710/daedalusData/commit/1e703b13b14cf6e31b393116ff502473c48768c9))
* update happy-dom dependency to version 20.0.11 ([d0e991b](https://github.com/alexv710/daedalusData/commit/d0e991ba9eba7f3de36c0f4b54879d167edc757d))
* update Jupyter Notebook token to empty string for security ([c94de80](https://github.com/alexv710/daedalusData/commit/c94de80576b292d1b543c2a1c93b81258d28160a))
* **deps:** update lock semantic-release version to ^24.2.9 ([f4976bf](https://github.com/alexv710/daedalusData/commit/f4976bf29aecb8f4125cb7c850276f94b2420388))
* Update mounted volumes path in docker compose ([633e36d](https://github.com/alexv710/daedalusData/commit/633e36db724cae8e6e54ee5b4e252590df3e5278))
* update numpy version constraint for compatibility ([a3dbb9c](https://github.com/alexv710/daedalusData/commit/a3dbb9cf845486ac4e5b4ae31914b33ee17a3d95))
* update postinstall script and adjust test environment settings ([e424081](https://github.com/alexv710/daedalusData/commit/e424081c9529cbf0c120271723a501a32c5c08a6))
* **deps:** update requests and urllib3 to address security vulnerabilities ([2efdcc7](https://github.com/alexv710/daedalusData/commit/2efdcc74463d014fc30dea103c899be6ebd7e23e))
* upgrade @rollup/rollup-linux-x64-gnu from 4.9.5 to 4.53.3 ([f4e20a5](https://github.com/alexv710/daedalusData/commit/f4e20a535bd2a24602b66654730953d6f7bfefe4))
* use vuetify components for the detail window in order for the theme to adjust automatically ([1159547](https://github.com/alexv710/daedalusData/commit/1159547566249a5649f1019c1d3c12ace3c07bf6))
* v-model instead of model value ([d6c3ebb](https://github.com/alexv710/daedalusData/commit/d6c3ebb9065684ce593ff5ba6d48e79177f48274))

### Performance Improvements

* :zap: simplify the image size application to the instanced meshes, was convoluted before ([758bcbe](https://github.com/alexv710/daedalusData/commit/758bcbed355838573d30e366ce109cb66d0e3743))
* Rebuild the store to keep the selected and highlighted instances as arrays, to prevent iterating over all the images one by one, otherwise adding and removing the selection or highlighting gets really slow ([1c66d65](https://github.com/alexv710/daedalusData/commit/1c66d65044ee36b0fa6b148a0afe13fcfe945d46))

## [1.0.0-dev.7](https://github.com/alexv710/daedalusData/compare/v1.0.0-dev.6...v1.0.0-dev.7) (2025-12-26)

### Features

* implement file handling API with content type support ([e80816e](https://github.com/alexv710/daedalusData/commit/e80816e79aa54c289df7546b8e90c759d48b8583))

### Bug Fixes

* bind stepper item values to ensure proper functionality ([a33a106](https://github.com/alexv710/daedalusData/commit/a33a10606879ceed57e813810e5e2a8f66ca066c))
* reorder attributes in button element for consistency ([cf5ca08](https://github.com/alexv710/daedalusData/commit/cf5ca08ac5895792a7fa9701645e9169f3a68235))
* update CodeQL action to version 4 for improved analysis ([9effcb3](https://github.com/alexv710/daedalusData/commit/9effcb3682f1df129e3a34bfe78f5b98a92acc19))
* update docker-compose configuration and improve pnpm handling ([1e703b1](https://github.com/alexv710/daedalusData/commit/1e703b13b14cf6e31b393116ff502473c48768c9))
* update happy-dom dependency to version 20.0.11 ([d0e991b](https://github.com/alexv710/daedalusData/commit/d0e991ba9eba7f3de36c0f4b54879d167edc757d))
* update Jupyter Notebook token to empty string for security ([c94de80](https://github.com/alexv710/daedalusData/commit/c94de80576b292d1b543c2a1c93b81258d28160a))
* update numpy version constraint for compatibility ([a3dbb9c](https://github.com/alexv710/daedalusData/commit/a3dbb9cf845486ac4e5b4ae31914b33ee17a3d95))
* update postinstall script and adjust test environment settings ([e424081](https://github.com/alexv710/daedalusData/commit/e424081c9529cbf0c120271723a501a32c5c08a6))
* **deps:** update requests and urllib3 to address security vulnerabilities ([2efdcc7](https://github.com/alexv710/daedalusData/commit/2efdcc74463d014fc30dea103c899be6ebd7e23e))

## [1.0.0-dev.6](https://github.com/alexv710/daedalusData/compare/v1.0.0-dev.5...v1.0.0-dev.6) (2025-12-26)

### Bug Fixes

* upgrade @rollup/rollup-linux-x64-gnu from 4.9.5 to 4.53.3 ([f4e20a5](https://github.com/alexv710/daedalusData/commit/f4e20a535bd2a24602b66654730953d6f7bfefe4))

## [1.0.0-dev.5](https://github.com/alexv710/daedalusData/compare/v1.0.0-dev.4...v1.0.0-dev.5) (2025-04-19)

### Features

* add size constraint to atlas generation and improve compatibility ([dabb4a1](https://github.com/alexv710/daedalusData/commit/dabb4a157108510f459aac8c7ed5b31cfd1b8305))
* bump version ([f9d1e89](https://github.com/alexv710/daedalusData/commit/f9d1e894dd157c96f67c82db5c453ad00beb6a3e))
* decouple atlas generation from metadata existance ([15f68ff](https://github.com/alexv710/daedalusData/commit/15f68ff5e94e1534eb514c989fb70a57e449ac6f))
* fetch all files via a server route ([e1b74a5](https://github.com/alexv710/daedalusData/commit/e1b74a52129abc1ce66feb8d687986b2e08115d6))

### Bug Fixes

* ignore the semantic versioning commits in the commitlint and lint js ([6d07687](https://github.com/alexv710/daedalusData/commit/6d07687633c2e0bef5ce0db852afffc8cf9aaeb2))
* remove the unocss font, as fetching it always failed ([db4d013](https://github.com/alexv710/daedalusData/commit/db4d0139e185bb3d1e71a114944cbfc571c56ae1))
* set alpha to 0 for atlas background ([cd37956](https://github.com/alexv710/daedalusData/commit/cd3795601c663ad8a4f63406fe323e5424740e91))

## [1.0.0-dev.5](https://github.com/alexv710/daedalusData/compare/v1.0.0-dev.4...v1.0.0-dev.5) (2025-04-07)

### Features

* add size constraint to atlas generation and improve compatibility ([dabb4a1](https://github.com/alexv710/daedalusData/commit/dabb4a157108510f459aac8c7ed5b31cfd1b8305))
* bump version ([f9d1e89](https://github.com/alexv710/daedalusData/commit/f9d1e894dd157c96f67c82db5c453ad00beb6a3e))
* decouple atlas generation from metadata existance ([15f68ff](https://github.com/alexv710/daedalusData/commit/15f68ff5e94e1534eb514c989fb70a57e449ac6f))
* fetch all files via a server route ([e1b74a5](https://github.com/alexv710/daedalusData/commit/e1b74a52129abc1ce66feb8d687986b2e08115d6))

### Bug Fixes

* ignore the semantic versioning commits in the commitlint and lint js ([6d07687](https://github.com/alexv710/daedalusData/commit/6d07687633c2e0bef5ce0db852afffc8cf9aaeb2))
* set alpha to 0 for atlas background ([cd37956](https://github.com/alexv710/daedalusData/commit/cd3795601c663ad8a4f63406fe323e5424740e91))

## [1.0.0-dev.5](https://github.com/alexv710/daedalusData/compare/v1.0.0-dev.4...v1.0.0-dev.5) (2025-04-07)

### Features

* add size constraint to atlas generation and improve compatibility ([dabb4a1](https://github.com/alexv710/daedalusData/commit/dabb4a157108510f459aac8c7ed5b31cfd1b8305))
* decouple atlas generation from metadata existance ([15f68ff](https://github.com/alexv710/daedalusData/commit/15f68ff5e94e1534eb514c989fb70a57e449ac6f))
* fetch all files via a server route ([e1b74a5](https://github.com/alexv710/daedalusData/commit/e1b74a52129abc1ce66feb8d687986b2e08115d6))

### Bug Fixes

* ignore the semantic versioning commits in the commitlint and lint js ([6d07687](https://github.com/alexv710/daedalusData/commit/6d07687633c2e0bef5ce0db852afffc8cf9aaeb2))
* set alpha to 0 for atlas background ([cd37956](https://github.com/alexv710/daedalusData/commit/cd3795601c663ad8a4f63406fe323e5424740e91))

## [1.0.0-dev.5](https://github.com/alexv710/daedalusData/compare/v1.0.0-dev.4...v1.0.0-dev.5) (2025-03-27)

### Features

* decouple atlas generation from metadata existance ([15f68ff](https://github.com/alexv710/daedalusData/commit/15f68ff5e94e1534eb514c989fb70a57e449ac6f))
* fetch all files via a server route ([e1b74a5](https://github.com/alexv710/daedalusData/commit/e1b74a52129abc1ce66feb8d687986b2e08115d6))

### Bug Fixes

* ignore the semantic versioning commits in the commitlint and lint js ([6d07687](https://github.com/alexv710/daedalusData/commit/6d07687633c2e0bef5ce0db852afffc8cf9aaeb2))

## [1.0.0-dev.5](https://github.com/alexv710/daedalusData/compare/v1.0.0-dev.4...v1.0.0-dev.5) (2025-03-25)

### Bug Fixes

* ignore the semantic versioning commits in the commitlint and lint js ([6d07687](https://github.com/alexv710/daedalusData/commit/6d07687633c2e0bef5ce0db852afffc8cf9aaeb2))

## [1.0.0-dev.5](https://github.com/alexv710/daedalusData/compare/v1.0.0-dev.4...v1.0.0-dev.5) (2025-03-11)

### Bug Fixes

* ignore the semantic versioning commits in the commitlint and lint js ([6d07687](https://github.com/alexv710/daedalusData/commit/6d07687633c2e0bef5ce0db852afffc8cf9aaeb2))

## [1.0.0-dev.4](https://github.com/alexv710/daedalusData/compare/v1.0.0-dev.3...v1.0.0-dev.4) (2025-03-11)

### Features

* :sparkles: support different aspect ratios and improve performance in finding hovered meshes ([631573f](https://github.com/alexv710/daedalusData/commit/631573fa4a8b8b1ef4c44dd551335e646b7b307e))

### Bug Fixes

* add the png file ending in the image detail window ([0bfecd2](https://github.com/alexv710/daedalusData/commit/0bfecd2fe62887d3daf1533df2fffe6b1cf62eb5))
* have all store states with imageids without the file ending ([2706ac1](https://github.com/alexv710/daedalusData/commit/2706ac12e91ff3c93df3af1b86b967db01144d94))
* remove the file ending from the keys, otherwise the map was undefined ([787992e](https://github.com/alexv710/daedalusData/commit/787992e3452a76d301728d55c70ec3883f353d85))
* use vuetify components for the detail window in order for the theme to adjust automatically ([1159547](https://github.com/alexv710/daedalusData/commit/1159547566249a5649f1019c1d3c12ace3c07bf6))

### Performance Improvements

* :zap: simplify the image size application to the instanced meshes, was convoluted before ([758bcbe](https://github.com/alexv710/daedalusData/commit/758bcbed355838573d30e366ce109cb66d0e3743))

## [1.0.0-dev.3](https://github.com/alexv710/daedalusData/compare/v1.0.0-dev.2...v1.0.0-dev.3) (2025-03-10)

## [1.0.0-dev.2](https://github.com/alexv710/daedalusData/compare/v1.0.0-dev.1...v1.0.0-dev.2) (2025-03-10)

### Bug Fixes

* :ambulance: fix nuxt version, as newer versions cause the vuetify theme to behave strangely ([6b51506](https://github.com/alexv710/daedalusData/commit/6b51506b74e46ee1ea1952030dd3ecada81fa0ab))

## 1.0.0-dev.1 (2025-03-10)

### Features

* :sparkles: Add a Boxplot chart for displaying the metadata ([bab0041](https://github.com/alexv710/daedalusData/commit/bab0041597cbb8256d7f16ac45d48736c160e52b))
* :sparkles: Add a label alphabet manager ([8d33fb4](https://github.com/alexv710/daedalusData/commit/8d33fb4d4ddddaddc6fe43053d58e3bda2e7244b))
* :sparkles: Add a new pinia store for thelabels and the required routes to manage the labels in json files in the mounted dir ([d034b29](https://github.com/alexv710/daedalusData/commit/d034b29d7e815eee1314d86a803609fb76c37085))
* :sparkles: Add a new stepper logic that allows to select successful steps and preview the data there on the index page] ([4f61d17](https://github.com/alexv710/daedalusData/commit/4f61d1753c9cf97500f09bf212df370d0a0ced23))
* :sparkles: Add a projection manifest in the notebook and add loading the projections form the currently selected projection in the frontend ([ed38fc8](https://github.com/alexv710/daedalusData/commit/ed38fc88132bf1082646e3c1943ea1e2233d3b1a))
* :sparkles: Add a very simplistic feature extraction for image and metadata to the notebook, this should be a template for any custom feature extraction ([36e9957](https://github.com/alexv710/daedalusData/commit/36e995763113b2a1a130302e28a9cc30086c6daa))
* :sparkles: Add a violin plot ([5b6c20a](https://github.com/alexv710/daedalusData/commit/5b6c20a08692135d2e9e95d2520f493772fafc97))
* :sparkles: Add an empty page for the Image component with an empty layout ([a3dc019](https://github.com/alexv710/daedalusData/commit/a3dc01977c0e414af3292c9a2e5da23b89594f07))
* :sparkles: Add an ugly projection selector and add it to the analysis page, still very ugly but Ill do styling and the whole overlay later ([9bfc3d6](https://github.com/alexv710/daedalusData/commit/9bfc3d6de312ed637ecc717d8542e3e7118ca829))
* :sparkles: Add delete label functionality ([050956f](https://github.com/alexv710/daedalusData/commit/050956f900480ca3d203a4ca899086d9d7c921ab))
* :sparkles: Add repulsion force, still - still a bit buggy ([6ea7b12](https://github.com/alexv710/daedalusData/commit/6ea7b12aa824b71ce6fda5afad884a848cf25299))
* :sparkles: Add Routes to fetch images and metadata ([78ca6ae](https://github.com/alexv710/daedalusData/commit/78ca6aecd2829b2fef3ba7c188dfb8a8f529f0fb))
* :sparkles: Add sample notebook calculating coordinates for the projection and provide them in individual json files for the frontend to mound and display ([68f10f6](https://github.com/alexv710/daedalusData/commit/68f10f6ed1aabb94cbd1495eac021bcc058599cb))
* :sparkles: Add size scaling of instances and update the three camera and max values for the spread sliders ([184a587](https://github.com/alexv710/daedalusData/commit/184a587228ad9b77daa72a192309c385c48811fe))
* :sparkles: Add the filtering functionality to the application, graying out unselected images, no effect yet on selection ([1d17a0b](https://github.com/alexv710/daedalusData/commit/1d17a0be793bd33eb63c797824e3997e92624cc6))
* :sparkles: Add the highlighting functionality by right clicking the labels and toggling them on and off, also listen to color change and labeled images ([72877cd](https://github.com/alexv710/daedalusData/commit/72877cd8fb385bb77de7affd7bedc115dd6809ae))
* :sparkles: Add the new layout with sidebars to the analysis page ([cc25711](https://github.com/alexv710/daedalusData/commit/cc25711927f7985c8fa46466cd3ea09158f22da2))
* :sparkles: Allow to add images to the selection ([4f3b412](https://github.com/alexv710/daedalusData/commit/4f3b4123e902ffbd2a2c16bede1c6d67d4c5d554))
* :sparkles: Beautify the barchart component ([7361978](https://github.com/alexv710/daedalusData/commit/7361978d1bf774e1cbc3523e3a66a0cfa39ec8df))
* :sparkles: Extend the functionality in the labelStore to add images to labels and reuse as much as possible from the existing routes ([468d34d](https://github.com/alexv710/daedalusData/commit/468d34daac338d7825879e499146471084d6b5a8))
* :sparkles: Extend the label store for adding images to labels ([aaa628e](https://github.com/alexv710/daedalusData/commit/aaa628e92e3291c013a4ce1a3ffc498091fd642c))
* :sparkles: extend the type route to work for all directories, as needed on the index page to show if the right data is present ([9d917bc](https://github.com/alexv710/daedalusData/commit/9d917bcee543ca5d1857c0867240e39db4095a60))
* :sparkles: Finish initial version of the detail image viewer, still rought, especially when to display the new window and when not needs to be improved ([d760c33](https://github.com/alexv710/daedalusData/commit/d760c331badd0d5d82e5cc2ba5eaf4fa7a040aad))
* :sparkles: Keep track of the selected projection also in the pinia store ([f6fb650](https://github.com/alexv710/daedalusData/commit/f6fb65058a2b62920c15b14cf83f8486fc17af3f))
* :sparkles: scale images in the atlas generation based on size ([9519bef](https://github.com/alexv710/daedalusData/commit/9519bef19cb2896f9bc4d6c385c2992ec7644194))
* :sparkles: Update the image highlight for all the selected images ([1ea8cf2](https://github.com/alexv710/daedalusData/commit/1ea8cf29eab418eafcb233d4540e1917e5673b9f))
* :sparkles: Very simplistic component showing the full image for a separate window ([f77049d](https://github.com/alexv710/daedalusData/commit/f77049d2d5aab69f7f87c7c48f7b1d7fe550041a))
* :sparkles: Wrapper, dialog window and changed layout for improved manu handling to add and remove charts on demand ([9019541](https://github.com/alexv710/daedalusData/commit/9019541c45a92cd6f913e4c15ab63f8edbea8619))
* Add a proper loading page that shows what is already done and gives intruction on what is missing ([3dd43bc](https://github.com/alexv710/daedalusData/commit/3dd43bce895e946cf754378e9638aaac24bd8892))
* add a very simplistic atlas generation as an api in nuxt ([bb8c0b4](https://github.com/alexv710/daedalusData/commit/bb8c0b4d55aee0d7e4e2b2621837e1acaa7e5727))
* Add button to link to the scene page ([447e23e](https://github.com/alexv710/daedalusData/commit/447e23e748c4e76659e80f9b6f9060c1bb0dbe2e))
* Add data dir ([cdb1344](https://github.com/alexv710/daedalusData/commit/cdb134457339203856a6f26f5c0116279592c969))
* Add docker build and ignore files ([5b6e4da](https://github.com/alexv710/daedalusData/commit/5b6e4da5c715f2c1ea13a74717edb8e5711e2e65))
* add image store that keeps track of the metadata and the images ([623230a](https://github.com/alexv710/daedalusData/commit/623230a35e7a27a4ec6fc0f661a383952368c4b4))
* Add init db script ([896fdc7](https://github.com/alexv710/daedalusData/commit/896fdc7bc840dbd2e7321d9ba6ef65fc4c42a06c))
* add initial version of the lasso tool and being able to fetch the metadata when clicking/selecting images ([ef11c95](https://github.com/alexv710/daedalusData/commit/ef11c958623f5f0a2b22248cead020c7cf61bdd1))
* Add logic to draw multiple lassos with holding control and make the selection highlight overrule the hover highlight ([102d8e7](https://github.com/alexv710/daedalusData/commit/102d8e79b9e8c01b65ea63079dec2c6cfaa1d6e9))
* Add notebook placeholder ([4cfb951](https://github.com/alexv710/daedalusData/commit/4cfb951619105c32fbe543f129743494d91ac7d0))
* Add simple three dummy scene with controls and resizing ([dee747e](https://github.com/alexv710/daedalusData/commit/dee747e9adc818fe4ea5a8e32c980d7372f1798e))
* Add sqllite schema ([a1b9b7c](https://github.com/alexv710/daedalusData/commit/a1b9b7c3d87f5af5fdfadbf09a327d7d44dd4a77))
* Add test dataset from kaggel as showcase and testing, with image and metadata ([d777892](https://github.com/alexv710/daedalusData/commit/d777892042405966f5a57ab28676e16cfc76c433))
* Add the atlas creation button and a preview on the index page ([37b551f](https://github.com/alexv710/daedalusData/commit/37b551fb3988eb3dda18b7ff4c57542b51e1980d))
* Add vitesse template for nuxt ([5738a05](https://github.com/alexv710/daedalusData/commit/5738a059c4c9fd8984a6d75af2cc33177cef3b6a))
* also update the vuetify theme ([94e8c37](https://github.com/alexv710/daedalusData/commit/94e8c3776aa2e5ef41d146af28c7aabe708e30c5))
* Basic starter page, that gives a preview of the available image data ([f9af841](https://github.com/alexv710/daedalusData/commit/f9af841aba11024b5d43657fca4a1e5de25a6aad))
* extend image store to keep track of selected and highlighted images ([23d1787](https://github.com/alexv710/daedalusData/commit/23d1787d03e45d5d9ef0b3fd7ef67ccae1bd4cea))
* initial setup for showing the images and adding controls ([95d4c9f](https://github.com/alexv710/daedalusData/commit/95d4c9faeca64439dfea09c2a1a85197b6c63c75))

### Bug Fixes

* :bug: Correct highlighting behaviour when left clicking images to lock in the detail window (was not resetting correctly) ([971af76](https://github.com/alexv710/daedalusData/commit/971af76e8e939deff8459a6fe517895354699671))
* :bug: Correct issue that on first render instance backgrounds were not transparent, by adding a slightly higher alpha test and explicit initRendering ([9d2c31a](https://github.com/alexv710/daedalusData/commit/9d2c31a6d0668119c871e38f318e5cb4c835bedd))
* :bug: Mainly ensuring that the instanceToKeyMap is loaded before the scene is initialized, as well as other smaller fixes ([cf1daa8](https://github.com/alexv710/daedalusData/commit/cf1daa8265487035a7dabf117b188d708a81fa49))
* :bug: unselecting categorical values leaves the null values unaffected, previously it would also filter the null values ([5bdcbcf](https://github.com/alexv710/daedalusData/commit/5bdcbcf18d08b4fcb2d8e787476e2876a77c197f))
* :pencil2: Reference the sceneRef correctly, before I reference the const scene in some cases ([68320bc](https://github.com/alexv710/daedalusData/commit/68320bcc7d53a560593cc580097ee3741d80d68a))
* Clear the chart if no images are selected ([bcf183d](https://github.com/alexv710/daedalusData/commit/bcf183db2e3dea7158afb4bd08a1dd80c3e89a67))
* Confused light and dark mode for the scene background color ([7cc0111](https://github.com/alexv710/daedalusData/commit/7cc0111644b5a48db5fcc03ce6a24051e0f8be8d))
* Debug lasso as boolean and not string ([885e1f7](https://github.com/alexv710/daedalusData/commit/885e1f7e3f1a05ca99c8a29bce76d86a251c7e68))
* df converstion was missing ([ef3ffc2](https://github.com/alexv710/daedalusData/commit/ef3ffc2f38c91bef86148d6af2372436627ce919))
* enable removing a specific violin chart ([d02fc9e](https://github.com/alexv710/daedalusData/commit/d02fc9e92bbf346a100136adee07ebb940e042e5))
* fetch actual image dimensions for the atlas generation ([496aadd](https://github.com/alexv710/daedalusData/commit/496aaddb214b82d85a1d079b3e302828f0cf7434))
* Had issues with docker nitro sock being occupied, rm the process at the start of the compose command to fix this ([d2acfa7](https://github.com/alexv710/daedalusData/commit/d2acfa77b27de8fe675365745838cb2893c39992))
* Update mounted volumes path in docker compose ([633e36d](https://github.com/alexv710/daedalusData/commit/633e36db724cae8e6e54ee5b4e252590df3e5278))
* v-model instead of model value ([d6c3ebb](https://github.com/alexv710/daedalusData/commit/d6c3ebb9065684ce593ff5ba6d48e79177f48274))

### Performance Improvements

* Rebuild the store to keep the selected and highlighted instances as arrays, to prevent iterating over all the images one by one, otherwise adding and removing the selection or highlighting gets really slow ([1c66d65](https://github.com/alexv710/daedalusData/commit/1c66d65044ee36b0fa6b148a0afe13fcfe945d46))
