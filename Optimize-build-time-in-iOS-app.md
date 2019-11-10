### Tips to optimize build time
* Xcode 상단에 빌드시간 나오게 하기
```bash
defaults write com.apple.dt.Xcode ShowBuildOperationDuration -bool YES
```

* 빌드 오래 걸리는 소스 경고 나오게 하기: `Other Swift Flags`에 아래 추가
```
-Xfrontend -warn-long-function-bodies=100
-Xfrontend -warn-long-expression-type-checking=100
```

* Debug 빌드시 `Build Active Architecture Only`를 `YES`로 설정

* Setting Compilation Mode to 'Incremental and Optimisation Mode to  On

* dSYM file 안만들기
Avoiding building dsyms (debug symbols) – which is a trade-off between having symbols available while debugging and compile time. You can configure this under project settings in Xcode

* Build with timing summary is an option you can choose Product-> Perform Action -> Build with timing summary, which will let you see the time taken to compile source files and process execution when Xcode builds your project

* Parallel build
open your scheme editor, select “Build” in the sidebar and make sure “Parallelize Build” is checked at the top.

### Reference
* 분석: https://github.com/RobertGummesson/BuildTimeAnalyzer-for-Xcode
* https://medium.com/@joshgare/8-tips-to-speed-up-your-swift-build-and-compile-times-in-xcode-73081e1d84ba
* https://github.com/fastred/Optimizing-Swift-Build-Times
* https://patrickbalestra.com/blog/2018/08/27/improving-your-build-time-in-xcode-10.html
* https://www.zomato.com/blog/ios-compile-time
* https://www.hackingwithswift.com/quick-start/swiftui/how-to-use-instruments-to-profile-your-swiftui-code-and-identify-slow-layouts
* https://hackernoon.com/speed-up-swift-compile-time-6f62d86f85e6

