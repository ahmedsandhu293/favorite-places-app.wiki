## Spacing

| Class         | Property        |
|---------------|-----------------|
| `top0`        | top: 0          |
| `top`         | top: Spacing.V1 |
| `top1_3`      | top: Spacing.V1_3 |
| `top2`        | top: Spacing.V2 |
| `top2_5`      | top: Spacing.V2_5 |
| `top2_6`      | top: Spacing.V2_6 |
| `top3`        | top: Spacing.V3 |
| `top4`        | top: Spacing.V4 |
| `top5`        | top: Spacing.V5 |
| `top6`        | top: Spacing.V6 |
| `top7`        | top: Spacing.V7 |
| `top8`        | top: Spacing.V8 |
| `topN8`       | top: -Spacing.V6_8 |
| `top9`        | top: Spacing.V9 |
| `top10`       | top: Spacing.V10 |
| `top11`       | top: Spacing.V11 |
| `top12`       | top: Spacing.V12 |
| `top13`       | top: Spacing.V13 |
| `top14`       | top: Spacing.V14 |
| `right0`      | right: 0        |
| `right`       | right: Spacing.H2 |
| `bottom0`     | bottom: 0       |
| `bottom`      | bottom: Spacing.V1 |
| `bottom0_5`   | bottom: Spacing.V0_5 |
| `bottom2`     | bottom: Spacing.V2 |
| `bottomV2_2`  | bottom: Spacing.V2_2 |
| `bottom1`     | bottom: 4       |
| `bottom3`     | bottom: Spacing.V3 |
| `bottom4`     | bottom: Spacing.V4 |
| `bottom4_1`   | bottom: Spacing.V4_1 |
| `bottom4_2`   | bottom: Spacing.V4_2 |
| `bottom4_5`   | bottom: Spacing.V4_5 |
| `bottom5`     | bottom: Spacing.V5 |
| `bottom6`     | bottom: Spacing.V6 |
| `bottom7`     | bottom: Spacing.V7 |
| `bottom8`     | bottom: Spacing.V8 |
| `bottom9`     | bottom: Spacing.V9 |
| `bottom10`    | bottom: Spacing.V10 |
| `bottom10_5`  | bottom: Spacing.V10_5 |
| `bottom11`    | bottom: Spacing.V11 |
| `bottom12`    | bottom: Spacing.V12 |
| `bottom13`    | bottom: Spacing.V13 |
| `bottom14`    | bottom: Spacing.V14 |
| `bottom15`    | bottom: Spacing.V15 |
| `bottom16`    | bottom: Spacing.V16 |
| `bottom18`    | bottom: Spacing.V18 |
| `bottom19`    | bottom: Spacing.V19 |
| `bottom20`    | bottom: Spacing.V20 |
| `bottom20_5`  | bottom: Spacing.V20_5 |
| `bottom21`    | bottom: Spacing.V21 |
| `bottom21_5`  | bottom: Spacing.V21_5 |
| `bottom28`    | bottom: Spacing.V28 |
| `bottom60`    | bottom: 40       |
| `bottom40`    | bottom: 40       |
| `left`        | left: Spacing.H2 |
| `left8`       | left: Spacing.H7 |

---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <View style={[CSS.positionRelative]}>
   <Text style={[CSS.positionAbsolute, CSS.bottom11]}>Hello World!</Text>
  </View>
)}
