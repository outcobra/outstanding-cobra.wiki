# Server Names

| Number | Server Name | Purpose    | In use                        |
| ------ | ----------- | ---------- | ----------------------------- |
| 1      | Triton      | Production | :negative_squared_cross_mark: |
| 2      | Proteus     |            | :negative_squared_cross_mark: |
| 3      | Nereid      | Beta       | :large_blue_circle: (Planned) |
| 4      | Larissa     | Staging    | :white_check_mark:            |
| 5      | Galatea     |            | :negative_squared_cross_mark: |
| 6      | Despina     |            | :negative_squared_cross_mark: |
| 7      | Thalassa    |            | :negative_squared_cross_mark: |
| 8      | Naiad       |            | :negative_squared_cross_mark: |



# Used

## Nereid (beta.outcobra.school)

Nereid will be hosting our beta environment. This environment should be handled like production, since it is customer-facing.

Changes will be deployed on pushes to master every few weeks (except for hotfixes etc).

## Larissa (staging.outcobra.school)

Larissa is hosts our staging environment. This environment is deployed automatically on every push to develop and master and is therefore constantly changing.

This server is not intended to be stable and the database can be wiped anytime if necessary.