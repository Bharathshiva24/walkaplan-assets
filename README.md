# walkaplan-assets

Small, web-ready furniture models and surface textures for showing a home in 3D in the browser. Used by Walkaplan, and free for anyone to use.

- `models/`: GLB files, in metres, with WebP textures. They use `KHR_mesh_quantization`, which three.js reads without extra setup.
- `textures/`: tileable WebP maps. `_d` is colour, `_n` is the normal map (OpenGL), `_r` packs occlusion, roughness and metalness in red, green and blue. Fabrics, paint, plaster and wall tiles are neutral so they can be tinted.

## Use

```
https://cdn.jsdelivr.net/gh/Bharathshiva24/walkaplan-assets@1.0.0/models/armchair.glb
```

## Licence

Everything here is [CC0 1.0](LICENSE), effectively public domain. No credit is needed.

## Sources

These were made smaller from [Poly Haven](https://polyhaven.com) assets, which are CC0:

| File | Poly Haven asset |
| --- | --- |
| `models/armchair.glb` | [modern_arm_chair_01](https://polyhaven.com/a/modern_arm_chair_01) |
| `models/basket.glb` | [wicker_basket_01](https://polyhaven.com/a/wicker_basket_01) |
| `models/board.glb` | [wooden_cutting_board](https://polyhaven.com/a/wooden_cutting_board) |
| `models/bowl.glb` | [wooden_bowl_02](https://polyhaven.com/a/wooden_bowl_02) |
| `models/coffee.glb` | [modern_coffee_table_01](https://polyhaven.com/a/modern_coffee_table_01) |
| `models/coffeeround.glb` | [coffee_table_round_01](https://polyhaven.com/a/coffee_table_round_01) |
| `models/console.glb` | [modern_wooden_cabinet](https://polyhaven.com/a/modern_wooden_cabinet) |
| `models/dchaird.glb` | [dining_chair_02](https://polyhaven.com/a/dining_chair_02) |
| `models/fan.glb` | [ceiling_fan](https://polyhaven.com/a/ceiling_fan) |
| `models/lounge.glb` | [mid_century_lounge_chair](https://polyhaven.com/a/mid_century_lounge_chair) |
| `models/ottoman.glb` | [Ottoman_01](https://polyhaven.com/a/Ottoman_01) |
| `models/pachira.glb` | [pachira_aquatica_01](https://polyhaven.com/a/pachira_aquatica_01) |
| `models/pears.glb` | [food_pears_asian_01](https://polyhaven.com/a/food_pears_asian_01) |
| `models/plant1.glb` | [potted_plant_01](https://polyhaven.com/a/potted_plant_01) |
| `models/plant4.glb` | [potted_plant_04](https://polyhaven.com/a/potted_plant_04) |
| `models/pot.glb` | [ceramic_pot](https://polyhaven.com/a/ceramic_pot) |
| `models/roundtable.glb` | [round_wooden_table_01](https://polyhaven.com/a/round_wooden_table_01) |
| `models/tea.glb` | [tea_set_01](https://polyhaven.com/a/tea_set_01) |
| `models/vase1.glb` | [ceramic_vase_01](https://polyhaven.com/a/ceramic_vase_01) |
| `models/vase2.glb` | [ceramic_vase_02](https://polyhaven.com/a/ceramic_vase_02) |
| `models/vase4.glb` | [ceramic_vase_04](https://polyhaven.com/a/ceramic_vase_04) |
| `models/wine.glb` | [wine_bottles_01](https://polyhaven.com/a/wine_bottles_01) |
| `textures/dark_*.webp` | [american_walnut_veneer](https://polyhaven.com/a/american_walnut_veneer) |
| `textures/floor_herring_*.webp` | [herringbone_parquet](https://polyhaven.com/a/herringbone_parquet) |
| `textures/floor_light_*.webp` | [laminate_floor_02](https://polyhaven.com/a/laminate_floor_02) |
| `textures/floor_oak_*.webp` | [wood_floor](https://polyhaven.com/a/wood_floor) |
| `textures/linen_*.webp` | [rough_linen](https://polyhaven.com/a/rough_linen) |
| `textures/oak_*.webp` | [oak_veneer_01](https://polyhaven.com/a/oak_veneer_01) |
| `textures/paint_*.webp` | [painted_plaster_wall](https://polyhaven.com/a/painted_plaster_wall) |
| `textures/plaster_*.webp` | [beige_wall_001](https://polyhaven.com/a/beige_wall_001) |
| `textures/sky.webp` | [stone_pines](https://polyhaven.com/a/stone_pines) |
| `textures/stone_*.webp` | [floor_tiles_02](https://polyhaven.com/a/floor_tiles_02) |
| `textures/teddy_*.webp` | [curly_teddy_natural](https://polyhaven.com/a/curly_teddy_natural) |
| `textures/terrazzo_*.webp` | [terrazzo_tiles](https://polyhaven.com/a/terrazzo_tiles) |
| `textures/terry_*.webp` | [terry_cloth](https://polyhaven.com/a/terry_cloth) |
| `textures/tiles_*.webp` | [long_white_tiles](https://polyhaven.com/a/long_white_tiles) |
| `textures/velvet_*.webp` | [velour_velvet](https://polyhaven.com/a/velour_velvet) |
| `textures/walnut_*.webp` | [walnut_veneer](https://polyhaven.com/a/walnut_veneer) |
| `textures/weave_*.webp` | [hessian_230](https://polyhaven.com/a/hessian_230) |

These were made for Walkaplan: `bed`, `bedb`, `bedc`, `dchair`, `dchairb`, `dchairc`, `sofa`, `sofab`, `sofac`, `sofad`, `toilet`, `tub`, `vanity` (models) and `art1`, `art2`, `art3`, `art4`, `art5`, `art6`, `art7`, `art8`, `marble`, `marblefloor` (textures).
