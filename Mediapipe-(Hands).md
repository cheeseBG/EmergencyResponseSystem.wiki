Appendix: https://google.github.io/mediapipe/solutions/hands.html

Mediapipe Hands
--------
MediaPipe Hands is a high-fidelity hand and finger tracking solution. It employs machine learning (ML) to infer 21 3D landmarks of a hand from just a single frame. 
Whereas current state-of-the-art approaches rely primarily on powerful desktop environments for inference, our method achieves real-time performance on a mobile phone, and even scales to multiple hands.

> ML Pipeline 

MediaPipe Hands utilizes an ML pipeline consisting of multiple models working together. A hand landmark model that operates on the cropped image region defined by the palm detector and returns high-fidelity 3D hand keypoints. Providing the accurately cropped hand image to the hand landmark model drastically reduces the need for data augmentation (e.g. rotations, translation and scale) and instead allows the network to dedicate most of its capacity towards coordinate prediction accuracy.

> Hand Landmark Model

After the palm detection over the whole image our subsequent hand landmark model performs precise keypoint localization of 21 3D hand-knuckle coordinates inside the detected hand regions via regression, that is direct coordinate prediction. The model learns a consistent internal hand pose representation and is robust even to partially visible hands and self-occlusions.

To obtain ground truth data, we have manually annotated ~30K real-world images with 21 3D coordinates, as shown below (we take Z-value from image depth map, if it exists per corresponding coordinate). To better cover the possible hand poses and provide additional supervision on the nature of hand geometry, we also render a high-quality synthetic hand model over various backgrounds and map it to the corresponding 3D coordinates.

<div align="center">
 <img src="https://user-images.githubusercontent.com/22993697/117603403-ebd45b80-b18d-11eb-86db-4bfd5daf0a12.png" width="70%" height="40%">
</div>
## Python Solution API

    import cv2
    import mediapipe as mp
    mp_drawing = mp.solutions.drawing_utils
    mp_hands = mp.solutions.hands


### For static images:
    with mp_hands.Hands(
        static_image_mode=True,
        max_num_hands=2,
        min_detection_confidence=0.5) as hands:
       for idx, file in enumerate(file_list):
        # Read an image, flip it around y-axis for correct handedness output (see
        # above).
        image = cv2.flip(cv2.imread(file), 1)
        # Convert the BGR image to RGB before processing.
        results = hands.process(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))

        # Print handedness and draw hand landmarks on the image.
        print('Handedness:', results.multi_handedness)
        if not results.multi_hand_landmarks:
          continue
        image_height, image_width, _ = image.shape
        annotated_image = image.copy()
        for hand_landmarks in results.multi_hand_landmarks:
          print('hand_landmarks:', hand_landmarks)
          print(
              f'Index finger tip coordinates: (',
              f'{hand_landmarks.landmark[mp_hands.HandLandmark.INDEX_FINGER_TIP].x * image_width}, '
              f'{hand_landmarks.landmark[mp_hands.HandLandmark.INDEX_FINGER_TIP].y * image_height})'
          )
          mp_drawing.draw_landmarks(
              annotated_image, hand_landmarks, mp_hands.HAND_CONNECTIONS)
        cv2.imwrite(
            '/tmp/annotated_image' + str(idx) + '.png', cv2.flip(annotated_image, 1))

### For webcam input:
    cap = cv2.VideoCapture(0)
    with mp_hands.Hands(
        min_detection_confidence=0.5,
        min_tracking_confidence=0.5) as hands:
      while cap.isOpened():
        success, image = cap.read()
        if not success:
          print("Ignoring empty camera frame.")
          # If loading a video, use 'break' instead of 'continue'.
          continue

        # Flip the image horizontally for a later selfie-view display, and convert
        # the BGR image to RGB.
        image = cv2.cvtColor(cv2.flip(image, 1), cv2.COLOR_BGR2RGB)
        # To improve performance, optionally mark the image as not writeable to
        # pass by reference.
        image.flags.writeable = False
        results = hands.process(image)

        # Draw the hand annotations on the image.
        image.flags.writeable = True
        image = cv2.cvtColor(image, cv2.COLOR_RGB2BGR)
        if results.multi_hand_landmarks:
          for hand_landmarks in results.multi_hand_landmarks:
            mp_drawing.draw_landmarks(
                image, hand_landmarks, mp_hands.HAND_CONNECTIONS)
        cv2.imshow('MediaPipe Hands', image)
        if cv2.waitKey(5) & 0xFF == 27:
          break
    cap.release()

## Our Hand Sign Algorithm

1. Each finger is distinguished by calculating whether it is `bent or straight.`

2. It tracks the position of the point under the palm to distinguish whether it is a `right or left hand.`

3. When using the left hand, `the pre-mapped command` is executed according to the number of bent fingers.

<img src="https://user-images.githubusercontent.com/51084152/119227755-7338ac00-bb4a-11eb-8880-51ae8b2dbdd7.png" width="50%" height="50%">

### Mapped Command

<img src="https://user-images.githubusercontent.com/22993697/117603944-2ee2fe80-b18f-11eb-9e97-7108990afb1b.png" width="40%" height="40%">

### API Documentation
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


