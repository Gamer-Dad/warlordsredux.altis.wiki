This is a python script to sort the asset files by cost. All assets must contain cost and it does not handle commented out assets well.
```
import re
from typing import List, Tuple

def find_matching_bracket(text: str, start_pos: int) -> int:
    """
    Find the position of the matching closing bracket, handling nested brackets.
    """
    stack = []
    for i in range(start_pos, len(text)):
        if text[i] == '{':
            stack.append('{')
        elif text[i] == '}':
            stack.pop()
            if not stack:
                return i
    return -1

def extract_comment_name(text: str) -> str:
    """
    Extract the readable name from the comment after the class definition.
    Returns empty string if no comment is found.
    """
    comment_match = re.search(r'//\s*"([^"]+)"', text)
    return comment_match.group(1) if comment_match else ""

def extract_class_blocks(text: str, outer_class_name: str) -> List[Tuple[str, int, str, int]]:
    """
    Extract class blocks from text and return them with their cost values and comment names.
    Returns a list of tuples: (full_class_text, cost_value, comment_name, original_position)
    """
    result = []
    pos = 0
    class_count = 0
    
    while True:
        # Find next class declaration
        class_match = re.search(r'\bclass\s+[A-Za-z0-9_]+', text[pos:])
        if not class_match:
            break
            
        class_start = pos + class_match.start()
        bracket_pos = text.find('{', class_start)
        if bracket_pos == -1:
            break
            
        # Find matching closing bracket
        closing_pos = find_matching_bracket(text, bracket_pos)
        if closing_pos == -1:
            break
            
        # Extract the full class block including any trailing comment
        end_pos = closing_pos + 1
        while end_pos < len(text) and text[end_pos] in ' \t':
            end_pos += 1
        if end_pos < len(text) and text[end_pos] == ';':
            end_pos += 1
            # Capture trailing comment if exists
            comment_match = re.match(r'\s*//[^\n]*', text[end_pos:])
            if comment_match:
                end_pos += comment_match.end()
        
        class_text = text[class_start:end_pos]
        
        # Extract cost value if this isn't the outer class
        if not class_text.startswith(f'class {outer_class_name}'):
            cost_match = re.search(r'cost\s*=\s*(\d+)', class_text)
            if cost_match:
                cost = int(cost_match.group(1))
                comment_name = extract_comment_name(class_text)
                result.append((class_text, cost, comment_name, class_count))
                class_count += 1
        
        pos = end_pos
        
    return result

def add_class_indentation(text: str, indent_level: int = 1) -> str:
    """
    Add proper indentation only to the class declaration line while preserving internal indentation.
    Uses 4 spaces for indentation.
    """
    indent = '    ' * indent_level  # 4 spaces per indentation level
    lines = text.split('\n')
    
    # Only indent the first line (class declaration)
    if lines:
        lines[0] = indent + lines[0].lstrip()
    
    return '\n'.join(lines)

def sort_classes(input_text: str) -> str:
    """
    Sort class definitions by cost and then by the readable name in comments.
    """
    # Find the opening of the outer class
    outer_class_match = re.search(r'class\s+([A-Za-z0-9_]+)\s*\{', input_text)
    if not outer_class_match:
        return input_text
    
    outer_class_name = outer_class_match.group(1)
    outer_class_start = outer_class_match.group(0)
    inner_classes_text = input_text[outer_class_match.end():]
    
    # Extract and sort class blocks
    class_blocks = extract_class_blocks(inner_classes_text, outer_class_name)
    # Sort by cost first, then by comment name if costs are equal
    sorted_blocks = sorted(class_blocks, key=lambda x: (x[1], x[2]))
    
    # Reconstruct the text with blank lines between classes
    result = outer_class_start + '\n'
    
    # Add classes with blank lines between them
    if sorted_blocks:
        result += '\n' + add_class_indentation(sorted_blocks[0][0])
        for block in sorted_blocks[1:]:
            result += '\n\n' + add_class_indentation(block[0])
    
    result += '\n};'
    
    return result

def process_file(input_path: str, output_path: str):
    """
    Process a file containing class definitions and write sorted output to a new file.
    """
    with open(input_path, 'r', encoding='utf-8') as f:
        content = f.read()
    
    sorted_content = sort_classes(content)
    
    with open(output_path, 'w', encoding='utf-8') as f:
        f.write(sorted_content)

# Example usage
if __name__ == "__main__":
    import sys
    
    if len(sys.argv) != 3:
        print("Usage: python script.py input_file output_file")
        sys.exit(1)
    
    input_file = sys.argv[1]
    output_file = sys.argv[2]
    
    try:
        process_file(input_file, output_file)
        print(f"Successfully sorted classes and wrote to {output_file}")
    except Exception as e:
        print(f"Error: {e}")
        sys.exit(1)
```