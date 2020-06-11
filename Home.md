Welcome to the github-slideshow wiki!
animals = ["dog" , "tiger" , "panther"]
while True:
    if len (animals) == 0 :
        print ("GoodBye!")
        break
    else: 
        inp = input ("add the name of anmial: ")
        if inp in animals:
            animals.remove (inp)
        else :
            animals.append (inp)
        print (animals)
