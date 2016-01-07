# Components an Prefabs

## PrefabModifier

Hiermit kann die Instanz der Prefab nachträglich modifiziert werden.
Position, Rotation und Scaling.

## PrefabConditions

Hiermit wird definiert was die Prefab in der Zelle bedeutet und von welchen anderen Faktoren die Prefab abhängt. Die wird mittels Tags erreicht.
`ownTags` definiert welche Tags durch diese Prefab gesetzt werden.
`mustHaveTags` sind Tags die bereits in der Zelle enthalten sein müssen.
`forbiddenTags` sind Tags die auf keinen Fall in der Zelle sein dürfen.