## Plan
Make A script to handle changing mesh visibility in response to collisions. The first collision will work with just the hand to change from a dirty state to a bare state. Then it will only respond to collisions from a mesh with a "Sheets" tag to switch to a clean state.

## Execution
`namespace WestgateVRTS
{
    public class sheetReplacer : MonoBehaviour
    {

        public bool isClean;
        public bool canUse;

        public string state;

        public GameObject dirtyModel;
        public GameObject bareModel;
        public GameObject cleanModel;

        // Use this for initialization
        void Start()
        {
            canUse = true;
            isClean = false;
            state = "dirty";
            bareModel.SetActive(false);
            cleanModel.SetActive(false);
        }

        void OnTriggerEnter(Collider col)
        {
            if (canUse == true)
            {
                canUse = false;
                StartCoroutine(useCoolDown());
                if (col.gameObject.tag == "Sheet" && state == "bare")
                {
                    isClean = true;
                    state = "clean";
                    bareModel.SetActive(false);
                    cleanModel.SetActive(true);
                }
                if (state == "dirty")
                {
                    //possibly spawn dirty sheet meshes
                    state = "bare";
                    dirtyModel.SetActive(false);
                    bareModel.SetActive(true);
                }
            }
        }

        IEnumerator useCoolDown()
        {

            float duration = 2f; // 3 seconds you can change this 
                                 //to whatever you want
            float normalizedTime = 0;
            while (normalizedTime < duration)
            {
                normalizedTime += Time.deltaTime;
                yield return null;
            }
            canUse = true;
        }
    }
}` 
The code here creates a variable to track the current state, whether the bed should respond to collisions, if the bed is currently clean and 3 GameObjects to store models that the code will switch between. on collision with the players hands the bed will switch to the "bare" state, stop itself from handling collisions for 3 seconds and toggle visibility of the "dirty" and "bare" models. the second collision will only trigger if the user is placing sheets onto the bed and will then toggle visibility on the "bare" and "clean" models.
## Result
The Code works as expected with the correct models displaying when they're supposed to.

## Issues
Currently waiting on the modeling team to model the bed.

## Fixes


## BUGS 
None known as of yet.
