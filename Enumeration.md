# Enumeration
This page describes enumeration used in swift language and summarize how to use enumeration properly in iOS programming.

## Contents
* Definitions/Syntax
  * Raw Value
  * Associated Value
* Practices of enumeration

## Details
### Definition/Syntax
```swift
//  An enumeration defines a common type for a group of related values and
// enables you to work with those values in a type-safe way within your code.
enum SomeEnumeration {
// enumeration definition goes here
}

//example with type
enum Gender :String{
case male
case female
}
enum Gender :String {
case male, female // in a single line like this, separated by commas
}

// Matching Enumeration Values with a Switch Statement
directionToHead = .south
switch directionToHead {
case .north:
    print("Lots of planets have a north")
case .south:
    print("Watch out for penguins")
case .east:
    print("Where the sun rises")
case .west:
    print("Where the skies are blue")
}



```

### Raw Value
```swift
enum Gender {
case male = 1 //error: enum case cannot have a raw value if the enum does not have a raw type
case female
}

Enum Genres:Int{
case One = 1001, Two = 2000, Three, Four, Five
}
print(Genres.Three) // prints "2001"

enum WeekDay :String {
case Monday
case Tuesday
func day() ->String { return self.rawValue }
}
print(WeekDay.Monday.day()) // prints Monday
```
```swift
// Raw Values
enum ASCIIControlCharacter: Character {
    case tab = "\t"
    case lineFeed = "\n"
    case carriageReturn = "\r"
}

// Implicitly Assigned Raw Values
enum PlanetRaw: Int {
    case mercury = 1, venus, earth, mars, jupiter, saturn, uranus, neptune
}

let earthsOrder = PlanetRaw.earth.rawValue
// earthsOrder is 3
enum CompassPointRaw: String {
    case north, south, east, west
}
let sunsetDirection = CompassPointRaw.west.rawValue
// sunsetDirection is "West"

// Initializing from a Raw Value
let possiblePlanet = PlanetRaw(rawValue: 7)

let positionToFind = 11
if let somePlanet = PlanetRaw(rawValue: positionToFind) {
    switch somePlanet {
    case .earth:
        print("Mostly harmless")
    default:
        print("Not a safe place for humans")
    }
} else {
    print("There isn't a planet at position \(positionToFind)")
}
```
### Associated Value
```swift
enum Student {
   case Name(String)
   case Mark(Int,Int,Int)
}
var studDetails = Student.Name("Swift")
var studMarks = Student.Mark(98,97,95)
switch studMarks {
   case .Name(let studName):
      println("Student name is: \(studName).")
   case .Mark(let Mark1, let Mark2, let Mark3):
      println("Student Marks are: \(Mark1),\(Mark2),\(Mark3).")
   default:
      println("Nothing")
}
```
```swift
// Associated Values
enum Barcode {
    case upc(Int, Int, Int, Int)
    case qrCode(String)
}
var productBarcode = Barcode.upc(8, 85909, 51226, 3)
productBarcode = .qrCode("ABCDEFGHIJKLMNOP")

switch productBarcode {
case .upc(let numberSystem, let manufacturer, let product, let check):
    print("UPC: \(numberSystem), \(manufacturer), \(product), \(check)")
case .qrCode(let productCode):
    print("QR code: \(productCode).")
}

productBarcode = Barcode.upc(8, 85909, 51226, 3)
switch productBarcode {
case let .upc(numberSystem, manufacturer, product, check):
    print("UPC : \(numberSystem), \(manufacturer), \(product), \(check).")
case let .qrCode(productCode):
    print("QR code: \(productCode).")
}
```

### Practices of enumeration
```swift
switch gender {
case .male: print(“Gender is male”)
case .female: print(“Gender is female”) // default case is not needed
}
```
```swift
// Recursive Enumerations
enum ArithmeticExpression {
    case number(Int)
    indirect case addition(ArithmeticExpression, ArithmeticExpression)
    indirect case multiplication(ArithmeticExpression, ArithmeticExpression)
}

indirect enum ArithmeticExpression2 {
    case number(Int)
    case addition(ArithmeticExpression2, ArithmeticExpression2)
    case multiplication(ArithmeticExpression2, ArithmeticExpression2)
}

let five = ArithmeticExpression.number(5)
let four = ArithmeticExpression.number(4)
let sum = ArithmeticExpression.addition(five, four)
let product = ArithmeticExpression.multiplication(sum, ArithmeticExpression.number(2))

func evaluate(_ expression: ArithmeticExpression) -> Int {
    switch expression {
    case .number(let value):
        return value
    case let .addition(lhs, rhs):
        return evaluate(lhs) + evaluate(rhs)
    case let .multiplication(lhs, rhs):
        return evaluate(lhs) * evaluate(rhs)
    }
}

print(evaluate(product))
```
### Reference
* https://medium.com/programming-in-swift/swift-enums-and-optionals-9ad9887e3c1e
* https://medium.com/@maximbilan/swift-enumerations-d5ea6cbd8d96
* https://medium.com/@jaumevn/swift-enums-f17f13b9999f
* https://medium.com/@nguyenminhphuc/reflection-of-enum-in-swift-ed5a31573f28
* https://medium.com/goodrequest/the-power-of-enum-in-swift-74b8a5d51d1f
* https://medium.com/s-for-swift/practical-usecases-of-an-enum-in-swift-part-1-41260f8cdf09
* https://medium.com/@noawitte/swift-color-theme-with-an-enumeration-47151b8524f
* https://medium.com/jinshine-%EA%B8%B0%EC%88%A0-%EB%B8%94%EB%A1%9C%EA%B7%B8/swift-%EC%97%B4%EA%B1%B0%ED%98%95-enumeration-73313afda39f
* https://medium.com/@akankshagupta2123/ios-swift-enumeration-cc195dc9c533
* https://medium.com/@praveenraman/enum-enumeration-in-swift-4-769837660359
* https://medium.com/white-falcon-dev/enumeration-in-swifty-way-523b83047e3f
* https://medium.com/@PhiJay/why-swift-enums-with-associated-values-cannot-have-a-raw-value-21e41d5ec11
* https://medium.com/swift-algorithms-data-structures/writing-basic-control-structures-in-swift-968d7d915547
* https://medium.com/@igroomgrim/swift-trick-how-to-add-a-computed-property-to-enumeration-cc90f8502e40
