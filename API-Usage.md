
**Maven:**

    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>

    <dependencies>	
        <dependency>
            <groupId>com.github.NoScapeDev</groupId>
            <artifactId>SupremeTags</artifactId>
            <version>VERSION</version>
        </dependency>
    <dependencies>

Version can be found on the latest releases [here](https://github.com/NoScapeDev/SupremeTags/releases)
***

## How to access the api class?

**1.** You will need to get an instance to check if it's enabled and to access the class.

`private final SupremeTags api = (SupremeTags) Bukkit.getPluginManager().getPlugin("SupremeTags");`

**2.** now you can access the api with:

`api#getTagAPI() `

`api#getTag();`

`api#getPlayerTag();`

`api#hasTag();`

`api#getAllTags();`

**3.** Make sure you set SupremeTags either soft-depend or depend:

## Tag API Events

`TagAssignEvent`
`TagBuyEvent`