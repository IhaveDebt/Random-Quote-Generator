# quotes.rb

QUOTES = [
  "Stay hungry, stay foolish.",
  "Code is like humor. When you have to explain it, it’s bad.",
  "First, solve the problem. Then, write the code.",
  "Simplicity is the soul of efficiency.",
  "Talk is cheap. Show me the code."
]

def random_quote
  QUOTES.sample
end

puts "💡 Quote of the Day:"
puts random_quote
