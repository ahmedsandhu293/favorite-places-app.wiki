## Properties

| Class      | Description                                                               |
|------------|---------------------------------------------------------------------------|
| `text12`   | Font size of 12 (scaled to `hp('1.15')`)                                  |
| `text14`   | Font size of 14 (scaled to `hp('1.33')`)                                  |
| `text16`   | Font size of 16 (scaled to `hp('1.5')`)                                   |
| `text16_5` | Font size of 16.5 (scaled to `hp('1.55')`)                                |
| `text17`   | Font size of 17 (scaled to `hp('1.65')`)                                  |
| `text17_2` | Font size of 17.2 (scaled to `hp('1.67')`)                                |
| `text18`   | Font size of 18 (scaled to `hp('1.72')`)                                  |
| `text19`   | Font size of 19 (scaled to `hp('1.78')`)                                  |
| `text19_2` | Font size of 19.2 (scaled to `hp('1.80')`)                                |
| `text20`   | Font size of 20 (scaled to `hp('1.90')`)                                  |
| `text22`   | Font size of 22 (scaled to `hp('2.10')`)                                  |
| `text24`   | Font size of 24 (scaled to `hp('2.30')`)                                  |
| `text28`   | Font size of 28 (scaled to `hp('2.40')`)                                  |
| `text30`   | Font size of 30 (scaled to `hp('2.75')`)                                  |
| `text31`   | Font size of 31 (scaled to `hp('2.85')`)                                  |
| `text32`   | Font size of 32 (scaled to `hp('3')`)                                     |
| `text36`   | Font size of 36 (scaled to `hp('3.26')`)                                  |
| `text38`   | Font size of 38 (scaled to `hp('3.60')`)                                  |



---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { useTheme } from '~/src/theme/ThemeContext';

const index = ()=>{
 const { fonts } = useTheme();
 return(
  <View>
   <Text style={[fonts.text20]}>Hello World!</Text>
  </View>
)}
