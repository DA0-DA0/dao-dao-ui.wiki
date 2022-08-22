A number of DAO DAO components include an accent gradient that has a color that is normally set by the dominant color of an image. For example, the voting card:

![image](https://user-images.githubusercontent.com/30676292/186034964-578441c6-3625-4dde-bc6c-39b0cb0cbc28.png)

For some of these accent colors we can use the [fast-average-color](https://github.com/fast-average-color/fast-average-color/blob/HEAD/docs/using.md#nodejs) library inside of `getStaticProps` to retrieve them. When page content is dynamic though (for example, when listing DAOs on the homepage) we need to hit an API for that information.

We have such an api at `fac.withoutdoing.com`. This has two routes:

1. `fac.withoutdoing.come/<image_url>` which returns a plaintext response containing the hex color of the specified image ([example](https://fac.withoutdoing.com/https://moonphase.is/image.svg)).
2. `fac.withoutdoing.com/show/<image_url>` which returns a nice visual that a human can look at ([example](https://fac.withoutdoing.com/show/https://images.unsplash.com/photo-1659878776072-2b002700a297)):

<img width="420" alt="image" src="https://user-images.githubusercontent.com/30676292/186034922-c20f6939-9739-44f1-850d-a29a9a95a457.png">

