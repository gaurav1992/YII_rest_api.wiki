Extract the folder into your web accessible folder.  There is a db file yii2-app.sql  import it into your phpmyadmin

API LINK:

To list all users:-   http://localhost/yii2-app/api/web/v1/users   With GET method

To view specific user:-   http://localhost/yii2-app/api/web/v1/users /id  With GET method
                     For example: http://localhost/yii2-app/api/web/v1/users/4

To update specific user:-   http://localhost/yii2-app/api/web/v1/users /id?name=raju&&age=45  With PATCH  or  PUT method
              For example: http://localhost/yii2-app/api/web/v1/users/4?name=raju&&age=65

To delete specific user:-   http://localhost/yii2-app/api/web/v1/users /id With DELETE  method
             For example: http://localhost/yii2-app/api/web/v1/users/4

To create a new  user:-   http://localhost/yii2-app/api/web/v1/users      With POST method

You can use Postman to test the api easily. Attached is the screenshot for your reference ![Screen shot for get all the user list  ](https://gm1.ggpht.com/vn5871wrrhEyliO2-Roc3o4HUO84yBfvOuAUqyYcLMTTXxAIRxSE3vx4o3MOOLSqU_-oc1nJXTyBaqvs6kT0hmAWVACcnl7tFzHSNpUvBjsYJQD4x00Xu5LH0yw27sB8MnF6pUb89tjxNDQp9h9PWxpooPBJeRlkOY6qC4Vg2WgjhCRyNdaIBDGdGeEI5IUxplvo8NFfQSQMV5uzLluPWvAEwExcRjOvbZqM2FyWKpUVTJ3XgWQKASRmQyNlrVkJwl9zprFYXizLEIFBDiVWOu5Az9hyxcPvYqH4cJglSoDQ0MQoXmAsB-d4o3toNblMPHIUWxWVv0vFyjpb1fCoKL8KO8-r_17mRQEg5U93ctRuhcvsPAQ63I3pydLEUXqhvAXVYhoJ4epQue3mir0jPvH6fCQDr_xa_gtg-RDFZWREweQAEJIDH30JxWOqYGLJki2oLE-hxs_PA_7FT6E6x_LsWtGAVPCUheJI3dVP42wwHtyd7nS6siDIEzIr50dhSf9ovboPp57Pr-H_rLJcBW3aAc6NRGpjCE6jDKc0xP7PXkTrOBiAbyo3RleJD9kR6pXAwGAlx2Ln_ck2-v9ttcX4rkvKHK0DGhR-UEHHjlGJn5D4tl_AW5C-EQw7c05oK5B8BjKs5RHhUeW7x0GtpTGfEFstmHr5aa0wxIT7DQxlfb-nW5k=s0-l75-ft-l75-ft)