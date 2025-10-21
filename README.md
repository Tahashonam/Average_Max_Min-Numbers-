# Average_Max_Min-Numbers-

    def max_min_average() :
      print(F"The largest number is : {max_number}")
      print(F"The smallest number is : {min_number}")
      print(F"The average is : {(int(average))}")

    
    while True :
      numbers = list(map(int, input("Enter numbers : ").split()))
    
      max_number = max(numbers)
      min_number = min(numbers)
      average = sum(numbers) / len(numbers)
      
      max_min_average()
