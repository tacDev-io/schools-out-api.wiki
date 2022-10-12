### Campus:
* id: number
* deleted: boolean
* name: string // unique
* admin: User
* users: User[]
* students: Student[]
* cars: Car[]
* carLine: CarLine
* createdAt: Date
* updatedAt: Date

***

### User:
* id: number
* deleted: boolean
* firstName: string
* lastName: string
* phoneNumber: string
* email: string // unique
* password: string
* token: string // for guardians during pickup authorization, changes daily, 4 characters alphanumeric, random, not unique
* role: string // options: [“ADMIN”, ”TEACHER”, ”GUARDIAN”]
* campus: Campus[]
* car: Car
* createdAt: Date
* updatedAt: Date

***

### Student:
* id: number
* deleted: bool
* firstName: string
* lastName: string
* grade: number
* mode: string // options: [“WALK”, “BUS”, “CAR”]
* status: string // ex. “PRESENT”,  “ABSENT”,  “DISMISSED”,  “OTHERNOTES”
* campus: Campus
* teacher: User
* car: Car
* bus: string // bus number
* createdAt: sql Date
* updatedAt: sql Date

***

### Car:
* id: number
* deleted: boolean
* tag: number // matches the labeled number on the physical car, 4 digits
* lane: number
* position: number
* campuses: Campus[]
* driver: User
* authorizedGuardians: []User
* students: Student[]
* currentLine: CarLine
* createdAt: sql Date
* updatedAt: sql Date

***

### CarLine
* id: number
* completed: boolean
* lanes: number // optional, >= 1, defaults to 1 if not set
* campus: Campus
* cars: []Car
* createdAt: sql Date
* updatedAt: sql Date
