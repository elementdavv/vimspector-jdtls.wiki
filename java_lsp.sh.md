java_lsp.sh
```
#! /bin/bash

JAR="$HOME/data/vim/jdt-language-server/plugins/org.eclipse.equinox.launcher_1.6.400.v20210924-0641.jar"
JDTLS="$HOME/data/vim/jdt-language-server/config_linux"
GRADLE_HOME="$HOME/data/vim/gradle" java \
  -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=1044 \
  -javaagent:$HOME/data/vim/lombok.jar \
  -Xbootclasspath/a:$HOME/data/vim/lombok.jar \
  -Declipse.application=org.eclipse.jdt.ls.core.id1 \
  -Dosgi.bundles.defaultStartLevel=4 \
  -Declipse.product=org.eclipse.jdt.ls.core.product \
  -Dlog.protocol=true \
  -Dlog.level=ALL \
  -Xms256m \
  -Xmx2g \
  -jar $(echo "$JAR") \
  -configuration $JDTLS \
  -data "$1" \
  --add-modules=ALL-SYSTEM \
  --add-opens java.base/java.util=ALL-UNNAMED \
  --add-opens java.base/java.lang=ALL-UNNAMED
```