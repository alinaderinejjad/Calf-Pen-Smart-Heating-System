# PCB design rules

[Project overview](../README.md) · [Board source](../Hardware/CalfPenHeating.PcbDoc) · [Layer views](PCB-Layout.pdf)

The editable rules live **inside the Altium PCB document**. Open the board in Altium Designer and use **Design → Rules** to inspect the scopes, priorities and constraints. This index describes the saved source. No rule was changed, enabled or disabled for this package.

| Native rule records | Enabled | Disabled |
| ---: | ---: | ---: |
| 53 | 50 | 3 |

> [!WARNING]
> The global different-net clearance is 0.200 mm. The board carries a net labelled `220V AC`. No dedicated mains clearance rule appears in the saved rules. A general copper gap does not establish sufficient insulation, creepage or clearance. Review mains separation and class membership independently before fabrication.

## Routing widths

Dimensions are in millimetres, rounded to 0.001 mm. Priority 1 takes precedence within the width rules when scopes overlap. These values describe constraints, not measured trace widths or load ratings.

| Priority | Rule | Scope | Minimum | Preferred | Maximum |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | `GND` | `InNetClass('GND')` | 0.254 | 1.500 | 5.000 |
| 2 | `12vpower` | `InNetClass('12V')` | 0.300 | 1.500 | 5.000 |
| 3 | `STMADC` | `InNetClass('STMADC')` | 0.254 | 0.300 | 1.000 |
| 4 | `ESP3.3power` | `InNetClass('ESP3.3')` | 0.300 | 1.500 | 5.000 |
| 5 | `STM3.3vpower` | `InNetClass('STM3.3')` | 0.254 | 1.500 | 5.000 |
| 6 | `5vpower` | `InNetClass('5V')` | 0.300 | 1.500 | 5.000 |
| 7 | `default` | `All` | 0.254 | 1.000 | 5.000 |

## Selected constraints

| Category | Stored setting |
| --- | --- |
| Clearance between different nets | 0.200 mm |
| Hole diameter | 0.500 to 5.000 mm |
| Hole-to-hole clearance | 0.300 mm |
| Minimum annular ring | 0.200 mm |
| Through via diameter | 1.700 mm minimum and preferred, 2.200 mm maximum |
| Via drill | 0.700 mm minimum and preferred, 0.900 mm maximum |
| Polygon relief | Four connections, 0.300 mm conductor width and 0.300 mm air gap |
| Mask expansion | 4 mil (0.1016 mm) solder mask, zero paste expansion |
| Component clearance | 0.254 mm horizontal and vertical |
| Component height | 25.4 mm maximum |
| Matched lengths | Six scopes, each with 1.000 mm tolerance |

### Scope checks for the next hardware revision

- The class records include `HVC`, `HV1` through `HV4`, and names with a literal `||  Class` suffix. For example, `STMADC  ||  Class` differs from the scope `InNetClass('STMADC')`. Inspect the actual matches in Altium before relying on these rules.
- The stored class list also lacks exact matches for several supply and interface scopes. Names mentioning ESP, SPI or I²C are rule names only. They do not establish the presence of that hardware.
- The board contains vias with a 1.270 mm outer diameter. Check their applicable constraints against the saved 1.700 mm minimum. Review masks and silkscreen separately because three manufacturing rules are disabled.

## Complete rule index

Every row comes from a record in the native `Rules6/Data` stream. The second scope is `All` for every rule. An enabled rule can still match no objects. The board remains authoritative for additional fields, layer settings and class definitions.

| Rule name | Rule kind | First scope | Priority | State |
| --- | --- | --- | ---: | --- |
| `AssemblyTestpoint` | AssemblyTestpoint | `All` | 1 | Enabled |
| `AssemblyTestPointUsage` | AssemblyTestPointUsage | `All` | 1 | Enabled |
| `Clearance` | Clearance | `All` | 1 | Enabled |
| `ComponentClearance` | ComponentClearance | `All` | 1 | Enabled |
| `DiffPairsRouting` | DiffPairsRouting | `All` | 1 | Enabled |
| `FabricationTestpoint` | FabricationTestpoint | `All` | 1 | Enabled |
| `FabricationTestPointUsage` | FabricationTestPointUsage | `All` | 1 | Enabled |
| `Fanout_BGA` | FanoutControl | `IsBGA` | 1 | Enabled |
| `Fanout_LCC` | FanoutControl | `IsLCC` | 2 | Enabled |
| `Fanout_SOIC` | FanoutControl | `IsSOIC` | 3 | Enabled |
| `Fanout_Small` | FanoutControl | `(CompPinCount < 5)` | 4 | Enabled |
| `Fanout_Default` | FanoutControl | `All` | 5 | Enabled |
| `Height` | Height | `All` | 1 | Enabled |
| `HoleSize` | HoleSize | `All` | 1 | Enabled |
| `HoleToHoleClearance` | HoleToHoleClearance | `All` | 1 | Enabled |
| `LayerPairs` | LayerPairs | `All` | 1 | Enabled |
| `MatchedLengths_2` | MatchedLengths | `InNetClass('STM_Expander_I2C')` | 1 | Enabled |
| `MatchedLengths` | MatchedLengths | `InNetClass('ESP-STM__SPI')` | 2 | Enabled |
| `MatchedLengths_1` | MatchedLengths | `InNetClass('ESP_LCD_I2C')` | 3 | Enabled |
| `MatchedLengths_4` | MatchedLengths | `InNetClass('STM_USART 1')` | 4 | Enabled |
| `MatchedLengths_5` | MatchedLengths | `InNetClass('STM_USART 2')` | 5 | Enabled |
| `MatchedLengths_3` | MatchedLengths | `InNetClass('STM_SW_Interface')` | 6 | Enabled |
| `MaximumViaCount` | MaximumViaCount | `All` | 1 | Enabled |
| `MinimumAnnularRing` | MinimumAnnularRing | `All` | 1 | Enabled |
| `MinimumSolderMaskSliver` | MinimumSolderMaskSliver | `All` | 1 | **Disabled** |
| `NetAntennae` | NetAntennae | `All` | 1 | Enabled |
| `PasteMaskExpansion` | PasteMaskExpansion | `All` | 1 | Enabled |
| `PlaneClearance` | PlaneClearance | `All` | 1 | Enabled |
| `PlaneConnect` | PlaneConnect | `All` | 1 | Enabled |
| `PolygonConnect` | PolygonConnect | `All` | 1 | Enabled |
| `RoutingCorners` | RoutingCorners | `All` | 1 | Enabled |
| `RoutingLayers` | RoutingLayers | `All` | 1 | Enabled |
| `RoutingPriority` | RoutingPriority | `All` | 1 | Enabled |
| `RoutingTopology` | RoutingTopology | `All` | 1 | Enabled |
| `RoutingVias` | RoutingVias | `All` | 1 | Enabled |
| `ShortCircuit` | ShortCircuit | `All` | 1 | Enabled |
| `SilkToBoardRegionClearance` | SilkToBoardRegionClearance | `All` | 1 | Enabled |
| `SilkToSilkClearance` | SilkToSilkClearance | `All` | 1 | **Disabled** |
| `SilkToSolderMaskClearance` | SilkToSolderMaskClearance | `IsPad` | 1 | **Disabled** |
| `SolderMaskExpansion` | SolderMaskExpansion | `All` | 1 | Enabled |
| `stm3.3` | SupplyNets | `InNetClass('STM3.3')` | 1 | Enabled |
| `3.3esp` | SupplyNets | `InNetClass('ESP3.3')` | 2 | Enabled |
| `12Vnoisy` | SupplyNets | `InNetClass('12V')` | 3 | Enabled |
| `5V` | SupplyNets | `InNetClass('5V')` | 4 | Enabled |
| `UnpouredPolygon` | UnpouredPolygon | `All` | 1 | Enabled |
| `UnRoutedNet` | UnRoutedNet | `All` | 1 | Enabled |
| `GND` | Width | `InNetClass('GND')` | 1 | Enabled |
| `12vpower` | Width | `InNetClass('12V')` | 2 | Enabled |
| `STMADC` | Width | `InNetClass('STMADC')` | 3 | Enabled |
| `ESP3.3power` | Width | `InNetClass('ESP3.3')` | 4 | Enabled |
| `STM3.3vpower` | Width | `InNetClass('STM3.3')` | 5 | Enabled |
| `5vpower` | Width | `InNetClass('5V')` | 6 | Enabled |
| `default` | Width | `All` | 7 | Enabled |

## Source integrity

The packaged PCB is byte-for-byte identical to the supplied board. The original rule data, class records, internal checker settings and any embedded historical state travel with it. Generated check reports are excluded. A rule inventory cannot certify the board or replace a fresh Altium check.

| Original data | SHA-256 |
| --- | --- |
| PCB document | `30ab5508abb4ce3ab152df02cc1c80878535fe3a32b35074976c1356c3beca17` |
| Rules6/Data | `b0c896c1bde6026eac7ac728ad40eb3f6715ad5939b0486ea8324bccc6e25cfe` |
