# config.json
Look in [config.example.json](https://github.com/ocboogie/app-launcher-2.0/blob/master/config.example.json) for example

| Name          | Type                                                                                           | Description                        |
|---------------|------------------------------------------------------------------------------------------------|------------------------------------|
| `style`       | object/css                                                                                     | Custom CSS                         |
| `folderPath`  | string/path                                                                                    | Uses a path as a root grid         |
| `hotkey`      | string/[accelerator](https://github.com/electron/electron/blob/master/docs/api/accelerator.md) | The hotkey open the app            |
| `hideFocus`   | boolean                                                                                        | When loses focus It hides          |
| `colors`      | array/colors                                                                                   | Randomly picks one of these colors |
| `rootGrid`    | Grid                                                                                           | The main grid that loads           |
| `windowsSize` | number                                                                                         | The size of the window             |
| `showHidden`  | boolean                                                                                        | Show hidden folders                |