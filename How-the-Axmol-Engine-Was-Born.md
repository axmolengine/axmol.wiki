**A message from the initiator of Axmol (WIP)**

As the initiator of the Axmol engine, I was recently asked by the community to share the story behind its creation. Although Axmol began as a fork of cocos2d-x-4.0 and remains closely tied to its legacy, its evolution is marked by personal growth, technical innovation, and the power of community collaboration.

**2019 – The Birth of Axmol**  
During 2017~2019, although our game project was based on cocos2d-x-2.x, I always paid attention to the updates and features of cocos2d-x on 3.x and the later release of cocos2d-x-4.0. Amidst a shifting focus by the official cocos team toward Cocos Creator, I resolved that if they stepped back, I would continue to maintain our engine, so I create a fork of cocos2d-x-4.0, Initially dubbed engine-v5 as a continuation of cocos2d-x-4.0 only a handful of contributors (including myself) were involved. I clearly remember the excitement of adding ASTC support and resolving the purple rendering issue in the simulator. Over time, the engine’s name evolved from engine-x to cocos-re, then ENGX, axis, axys, adxe, and finally, Axmol. After much community discussion, Axmol was cemented as the official name.

**2023 – The Milestone Release of Axmol 1.0.0**  
After three years of intensive development and collaboration with many dedicated developers, Axmol 1.0.0 was finally released in 2023. This milestone upgrade brought significant enhancements:
- **C++ Standard:** Updated from `C++11` to `C++17`.  
- **Platform Support:** Added Windows x64 support and modernized GL loading via glad.  
- **Graphics Improvements:** Expanded ASTC block size options, added ETC2 support, and integrated Google ANGLE as a GLES backend for broader Windows device compatibility.  
- **Extension Support:** Included frameworks such as FairyGUI, Live2D, ImGui and more.  
- **Audio Unification:** Standardized the audio library across platforms using OpenAL.  
- **CICD:** Complete github actions for ci checks to ensure code quality.

Overall, about 170 modifications were implemented. Initially, I maintained the engine in an almost amateur capacity, never expecting the vast attention it would garner. As more developers joined and contributed persistently—three to five passionate contributors remain active today—the project not only thrived but also pushed past numerous challenges and moments of doubt.

**Key Community Events:**  
- **October 1, 2022:** The engine was officially renamed to Axmol, a name it proudly retains today.  
- **Feb 10, 2023:** codeandweb (Famous for TexturePacker) add some tutorials for Axmol: https://www.codeandweb.com/texturepacker/tutorials/axmol.
- **April 23, 2023:** The Axmol Discord community was created by iAndy_HD3.  
- **Jun 12, 2023:** Spine official add Axmol as 3rd party runtime to it's main website: https://esotericsoftware.com/spine-runtimes#Axmol
- **December 7, 2023:** Danialias joined as the publicity committee member on a voluntary basis.  
- **Sep 28, 2023:** Axmol was added to the runtime list of FairyGUI, see: https://github.com/axmolengine/axmol/discussions/1359
- **January 5, 2024:** At the community’s request, a sponsorship channel was launched, despite my initial hesitations.  
- **May 18, 2024:** @iAndyHD3 Add axmol to awsome-cpp, see: https://github.com/fffaraz/awesome-cpp?tab=readme-ov-file#game-engine
- **May 2, 2025:** Axmol received sponsorships totaling US$10,000 across 66 transactions, all directed solely toward essential expenditures such as purchasing the domain (axmol.dev). I even began contemplating rewarding the top 10–20 code contributors, although the funds are currently managed by the Open Source Collective.  
- **March 16, 2025:** Noticing that the Open Source Collective's platform imposed fees as high as 10% (resulting in a \$432.30 loss on \$3000 in donations), due to my experience in developing online payment for the x-studio software, I developed an alternative PayPal sponsorship channel ([https://axmol.dev/donate/](https://axmol.dev/donate/)) with a much lower fee of only 3.43%. I sincerely hope that financial supporters will consider switching to this channel to maximize the impact of their contributions.

Since then, the Axmol engine and its community have continued to grow steadily. New versions are released every one to two months, often featuring major functional updates and optimizations that enhance the engine’s capabilities.

Each phase of Axmol’s journey reflects the passion, resilience, and unwavering commitment of its community. I am deeply grateful for every contribution, and I look forward to the exciting developments that the future holds.