**Chuanhu Chat** is translated to:

- English, by [ina111](https://github.com/ina111)
- Japanese, by [ina111](https://github.com/ina111)
- Korean, by [2p990i9hpral](https://github.com/2p990i9hpral)
- Swedish, by [PedroGruvhagen](https://github.com/PedroGruvhagen)

To translate **Chuanhu Chat** to another language:
- Fork the main branch
- Make a branch for the new translation as follows: `translation-xx_YY` where `xx_YY` is the language code (ex: en_US, ja_JP, ...)
- Add a new localization `.json` file in the `local` folder (You can make a copy of `en_US.json` and rename it to your language code)
- Oh, in fact, there are some strings in the `custom.js` that also need to be translated: <br />
  https://github.com/GaiZhenbiao/ChuanhuChatGPT/blob/32114456954a41817a3a164b585fa6daa28c4c26/assets/custom.js#L38-L67
  > Note: <br />
  > The language in `.json` locale is determined by terminal environment language and config.json language setting, while the language in `.js` locale file is determined by browser language setting.
- Happy translating
- Add your language option notes in `config_example.json`
- Write a pull request on GitHub