Welcome to the my-closure-compiler wiki!

#### 魔改 (2023/1/10)

- 新增 Compilation Level 支援 "bundle" (commit: [b667191](https://github.com/YauHsien/my-closure-compiler/commit/b667191866d844cb45f8e2e59ee838dc11d68ece))
  - 編譯 `bazel build //:all`
  - 輸出位置在 `/bazel-out/darwin-fastbuild/bin/compiler_shaded_bundle/closure-compiler-1.0-SNAPSHOT.jar`