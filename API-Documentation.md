## Hand Sign
### Our Hand Sign Algorithm

1. Each finger is distinguished by calculating whether it is `bent or straight.`

2. It tracks the position of the point under the palm to distinguish whether it is a `right or left hand.`

3. When using the left hand, `the pre-mapped command` is executed according to the number of bent fingers.

<img src="https://user-images.githubusercontent.com/51084152/119227755-7338ac00-bb4a-11eb-8880-51ae8b2dbdd7.png" width="50%" height="50%">


### Mapped Command

<img src="https://user-images.githubusercontent.com/22993697/117603944-2ee2fe80-b18f-11eb-9e97-7108990afb1b.png" width="40%" height="40%">

### API
    import lib.handsign.gesture

#### handedness(Float right_wrist_x_coordinates,Float left_wrist_x_coordinates)
* Parameter : 'x' coordinates of both wrist
* Return : String 'left' or 'right'

#### get_degree(List vector_1, List vector_2)
* Parameter : vector_1 & vector_2(calculated by three coordinates containing one finger)
* Return : Float degree

#### bent_or_straight(Float degree, Int thumb_check)
* Parameter : degree of finger, thumb_check(thumb = 1, none thumb = 0)
* Return : Int 1(bent) or 0(straight)

#### define_gesture(List hand_coordinates_list):
* Parameter : List of 21 hand coordinates(x, y)
* Return : List hand_state_info(Consist with five bent_or_straight info elements. It is listed in order from thumb to pinky.) <br>
  (e.g., [0,0,0,0,0] means that all fingers are straight.)

#### find_gesture(List hand_state_info, String handedness):
* Parameter : hand_state_info & handedness(both are described above)
* Return : String (Commands specified 'Mapping result' table)

## SR

**Code**

    from cv2 import dnn_superres

    try:
        # Create an SR object
        sr = dnn_superres.DnnSuperResImpl_create()

        # Read image
        image = cv2.imread('../../image/input.png')

        # Read the desired model
        path = "EDSR_x3.pb"
        sr.readModel(path)

        # Set the desired model and scale to get correct pre- and post-processing
        sr.setModel("edsr", 3)

        # Upscale the image
        result = sr.upsample(image)

        # Save the image
        cv2.imwrite("../../image/upscaled.png", result)

    except:
        print("error")

**Result**

<img src="https://user-images.githubusercontent.com/22993697/117601008-18857480-b188-11eb-9a42-4cb03ff6ada6.jpg" width="40%" height="40%">

[Input Image] 

<img src="https://user-images.githubusercontent.com/22993697/117601009-1a4f3800-b188-11eb-875e-7ce9c973a81f.jpg" width="40%" height="40%">
 
[Upscaled Image]
