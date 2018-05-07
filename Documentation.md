## Available Methods

| Method | Description |
| ------ | ----------- |
| [#run](#run) | Returns either an array or string. |
| [#latitude](#latitude) | Fetch the board size. |
| [#check](#check) | Calls HTTParty and returns the response. |
| [#assign_pieces](#assign_pieces) | Assign pieces on board. |
| [#pieces_to_assign](#pieces_to_assign) | Assigns n/2 pieces of board size. |
| [#assign_unique_pieces](#assign_unique_pieces) | Assigns unique coordinate by calling recursive. |
| [#attacking?](#attacking?) | Verifies attacking conditions. |
| [#horizontally?](#horizontally?) | Verifies for horizontally attacking queens. |
| [#vertically?](#vertically?) | Verifies for vertically attacking queens. |
| [#diagonally?](#diagonally?) | Verifies for diagonally attacking queens. |


#### run
Returns either an array or string.
```ruby
board_size = IpInfo.new(@ip).latitude
board = Board.new(board_size)
board.assign_pieces

result = board.attacking_coordinates
result.any? ? result : 'true'
```
#### latitude
Fetch the board size.
```ruby
geodata = check['loc']
fail 'Are you sure that place exists?' unless geodata
puts "geodata loc -> #{geodata}"
geodata.split(',').first.to_i
```
#### check
Fetch the board size
```ruby
response = HTTParty.get("http://ipinfo.io/#{@address}")
fail 'Whoops, are you connected to the Internet?' unless response
response
```
#### assign_pieces
Assign pieces on board.
```ruby
@pieces = Array.new(pieces_to_assign).map do
  piece = assign_unique_pieces
  coordinates << piece.coordinates
  piece
end
```
#### pieces_to_assign
Assigns n/2 pieces of board size.
```ruby
(@size / 2).floor
```

#### attacking_coordinates
Assigns coordinates to a piece.
```ruby
attacking_pairs.map do |pair|
  pair.map(&:coordinates)
end
```
#### assign_unique_pieces
Assigns unique coordinate by calling recursive.
```ruby
x = random_in_range
y = random_in_range

unless coordinates.include? [x, y]
  piece = Queen.new
  piece.coordinates = [x, y]
  return piece
end
assign_unique_pieces
```

#### attacking?
Verifies attacking conditions.
```ruby
  diagonally? || vertically? || horizontally?
```

#### horizontally?
Verifies for horizontally attacking queens.
```ruby
  axis?(:y)
```

#### vertically?
Verifies for vertically attacking queens.
```ruby
  axis?(:x)
```

#### diagonally?
Verifies for diagonally attacking queens.
```ruby
  difference_on_axis(:x) == difference_on_axis(:y)
```
