Unfortunately, so far and perhaps ever battlecode's own dependencies can only be downloaded from MIT's own host(US East AWS S3). Downloading directly from that s3 in China is doable, though the speed may be lower.

However, other dependencies like grade/java/scala stuff can be downloaded from mirror sites near/in China.

I downloaded `gradle` manually from its official website because my IntelliJ stuck when downloading it when configured gradle wrapper.

I installed and set env variable manually from command line (following the official command line guide)

Now modify `build.gradle`, replace `jcenter()` to
```
maven {
    url "http://maven.aliyun.com/nexus/content/groups/public/"
}
```

In project folder, run `gradle build` to see it works.

Once build works first run `gradle run`, then in client folder, the client is available to be properly used.